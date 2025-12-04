# CLAUDE.md - AI Assistant Guide for kit-smart-flow

**Last Updated:** 2025-12-04

## Project Overview

**kit-smart-flow** is a modern React-based smart inventory kitting workflow application designed as a UX prototype for warehouse and factory workers. It guides workers through a step-by-step kitting process with an optimized interface for industrial environments (large touch targets, high contrast, glove-friendly interactions).

**Project URL:** https://lovable.dev/projects/5970398d-3ca9-4b46-8971-70d6e7c30669

**Repository Type:** Lovable.dev project (auto-synced)

**Current State:** UX prototype with mock data, ready for backend integration

**Codebase Size:** ~1,086 lines of TypeScript/React code

---

## Tech Stack

### Core Framework
- **Vite 5.4.1** - Build tool with hot module replacement
- **React 18.3.1** - UI library with hooks
- **TypeScript 5.5.3** - Type safety (lenient config for rapid prototyping)
- **React Router DOM 6.26.2** - Client-side routing

### UI & Styling
- **shadcn/ui** - 49 pre-built accessible components based on Radix UI
- **Tailwind CSS 3.4.11** - Utility-first CSS framework
- **Lucide React 0.462.0** - Icon library (tree-shakeable)
- **tailwindcss-animate** - Animation utilities
- **class-variance-authority** - Component variant management

### State & Data Management
- **TanStack Query 5.56.2** - Server state management (configured but not actively used yet)
- **React Hook Form 7.53.0** - Form state management
- **Zod 3.23.8** - Schema validation

### Development Tools
- **Bun** - Primary package manager (bun.lockb present)
- **ESLint 9.9.0** - Linting with TypeScript support
- **@vitejs/plugin-react-swc** - Fast refresh with SWC compiler
- **lovable-tagger** - Lovable platform integration

---

## Directory Structure

```
/home/user/kit-smart-flow/
├── public/                          # Static assets
│   ├── favicon.ico
│   ├── placeholder.svg
│   └── robots.txt
│
├── src/                             # Source code
│   ├── components/                  # React components
│   │   ├── ui/                     # shadcn/ui components (49 files)
│   │   │   ├── button.tsx
│   │   │   ├── card.tsx
│   │   │   ├── dialog.tsx
│   │   │   └── ... (46 more)
│   │   ├── AppHeader.tsx           # Reusable header component
│   │   ├── KitPart.tsx             # Individual kit part display
│   │   ├── ScanPart.tsx            # Draggable floating scan button
│   │   └── StatusIndicator.tsx     # Status indicator dot
│   │
│   ├── hooks/                      # Custom React hooks
│   │   ├── use-mobile.tsx          # Mobile detection hook
│   │   └── use-toast.ts            # Toast notification hook
│   │
│   ├── lib/                        # Utility libraries
│   │   └── utils.ts                # cn() class utility
│   │
│   ├── pages/                      # Page components (screens)
│   │   ├── Index.tsx               # Dashboard/home
│   │   ├── NotificationScreen.tsx  # Job notification
│   │   ├── KitChecklistScreen.tsx  # Parts checklist
│   │   ├── SearchLocateScreen.tsx  # AI-powered search
│   │   ├── KitVerificationScreen.tsx # Photo verification
│   │   ├── SuccessScreen.tsx       # Completion screen
│   │   └── NotFound.tsx            # 404 page
│   │
│   ├── App.tsx                     # Main app with routing
│   ├── App.css                     # App-specific styles
│   ├── index.css                   # Global styles + CSS variables
│   └── main.tsx                    # Entry point
│
├── Configuration Files
│   ├── vite.config.ts              # Vite configuration
│   ├── tailwind.config.ts          # Tailwind configuration
│   ├── tsconfig.json               # TypeScript root config
│   ├── tsconfig.app.json           # TypeScript app config
│   ├── tsconfig.node.json          # TypeScript node config
│   ├── eslint.config.js            # ESLint configuration
│   ├── components.json             # shadcn/ui configuration
│   ├── postcss.config.js           # PostCSS configuration
│   ├── package.json                # Dependencies & scripts
│   └── bun.lockb                   # Bun lock file
│
└── README.md                        # Project documentation
```

---

## Application Architecture

### Workflow & User Journey

The application implements a **linear workflow** for kitting tasks:

```
1. Notification Screen (/notification)
   ↓ "View Kit Details"
2. Kit Checklist Screen (/kit-checklist)
   ↓ "Find Part" or floating scan button
3. Search & Locate Screen (/search-locate)
   ↓ AI-powered search & routing
4. Kit Verification Screen (/kit-verification)
   ↓ Photo capture & verification
5. Success Screen (/success)
   ↓ Return to Dashboard or next task
6. Dashboard (/)
```

### Key Features

**1. Job Notification System** (`/notification`)
- Displays new kit assignments
- Shows kit details, priority, and deadline
- Clear call-to-action for starting work

**2. Interactive Kit Checklist** (`/kit-checklist`)
- Real-time part status indicators (in-stock, low-stock, missing)
- Manual part marking capability
- Floating, draggable scan button for barcode scanning
- Part details: name, quantity, bin location
- Assigned worker and deadline countdown

**3. AI-Powered Search & Locate** (`/search-locate`)
- Smart search functionality
- AI suggestion chips:
  - "Nearest Bin"
  - "Alternate Part Available"
  - "Request Restock"
  - "Fastest Route"
- Search results with ETA and location guidance

**4. Visual Verification** (`/kit-verification`)
- Photo capture for documentation
- Multi-step verification checklist
- Success confirmation with auto-redirect

### State Management

**Current Pattern: Hybrid Approach**

1. **Server State (TanStack Query):**
   - Configured in `App.tsx` with QueryClientProvider
   - Ready for backend integration
   - No active queries yet (prototype phase)

2. **Local Component State:**
   - Primary state management method
   - Uses `useState` hooks extensively
   - Examples:
     - `SearchLocateScreen`: searchQuery, searchResults, selectedChip
     - `KitChecklistScreen`: scannedParts array
     - `KitVerificationScreen`: photoTaken, verified, showSuccess
     - `ScanPart`: position tracking for draggable button

3. **Toast Notifications:**
   - Custom `useToast` hook with reducer pattern
   - Dual toast system: shadcn/ui toast + Sonner library

4. **No Global Application State:**
   - No Redux, Zustand, or custom Context API
   - Navigation state managed by react-router-dom
   - Suitable for prototype; consider adding global state for production

### Routing Configuration

**File:** `/home/user/kit-smart-flow/src/App.tsx`

```typescript
<BrowserRouter>
  <Routes>
    <Route path="/" element={<Index />} />
    <Route path="/notification" element={<NotificationScreen />} />
    <Route path="/kit-checklist" element={<KitChecklistScreen />} />
    <Route path="/search-locate" element={<SearchLocateScreen />} />
    <Route path="/kit-verification" element={<KitVerificationScreen />} />
    <Route path="/success" element={<SuccessScreen />} />
    <Route path="*" element={<NotFound />} />
  </Routes>
</BrowserRouter>
```

**Navigation Patterns:**
- Programmatic navigation via `useNavigate()` hook
- Back button in AppHeader uses `navigate(-1)`
- Direct path navigation: `navigate('/path')`

---

## Styling System

### Tailwind CSS Configuration

**File:** `/home/user/kit-smart-flow/tailwind.config.ts`

**Custom Inventory Color Palette:**
```typescript
inventory: {
  blue: '#16A34A',   // Legacy compatibility (actually green)
  green: '#16A34A',  // Success/in-stock
  yellow: '#FBBF24', // Low stock warning
  red: '#DC2626',    // Missing/error
  orange: '#F97316', // Alerts
}
```

**Factory-Optimized Settings:**
- **Large font sizes** for readability (base: 1.125rem)
- **Extended spacing** values
- **0.5rem border radius** default
- **Dark mode support** via class strategy

### Global CSS Classes

**File:** `/home/user/kit-smart-flow/src/index.css`

**Factory-Specific Utilities:**
```css
.factory-card {
  /* Pre-styled card with shadow, border, padding */
}

.factory-button {
  /* Large touch targets (min 44px) for glove-wearing workers */
  /* touch-manipulation for better touch response */
}

.factory-input {
  /* Enhanced input sizing for industrial use */
}

.status-indicator {
  /* Colored dot indicators for part status */
}
```

**CSS Variables:**
- Comprehensive color system with light/dark mode support
- Defined in `:root` and `.dark` selectors
- Used throughout shadcn/ui components

### Styling Best Practices

1. **Use Tailwind utility classes** for most styling
2. **Use `cn()` utility** for conditional class merging:
   ```typescript
   import { cn } from "@/lib/utils";
   <div className={cn("base-classes", conditional && "conditional-classes")} />
   ```
3. **Leverage factory-specific classes** for consistency
4. **Maintain accessibility:**
   - Minimum 44px touch targets
   - High contrast colors
   - Proper ARIA labels

---

## Component Patterns

### shadcn/ui Components

**Location:** `/home/user/kit-smart-flow/src/components/ui/`

**49 Available Components:**
- Accordion, Alert Dialog, Aspect Ratio, Avatar
- Badge, Breadcrumb, Button, Calendar, Card
- Carousel, Chart, Checkbox, Collapsible, Command
- Context Menu, Dialog, Drawer, Dropdown Menu
- Form, Hover Card, Input, Input OTP, Label, Menubar
- Navigation Menu, Pagination, Popover, Progress
- Radio Group, Resizable, Scroll Area, Select
- Separator, Sheet, Sidebar, Skeleton, Slider, Sonner
- Switch, Table, Tabs, Textarea, Toast, Toaster
- Toggle, Toggle Group, Tooltip

**Usage Pattern:**
```typescript
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
  </CardHeader>
  <CardContent>
    <Button variant="default">Action</Button>
  </CardContent>
</Card>
```

**Component Characteristics:**
- Built on Radix UI primitives
- Fully typed with TypeScript
- Use Class Variance Authority (CVA) for variants
- Support `className` prop for customization
- Forward refs for DOM access

### Custom Business Components

**AppHeader** (`src/components/AppHeader.tsx`)
```typescript
interface AppHeaderProps {
  title: string;
  showBackButton?: boolean;
  className?: string;
}
```
- Reusable header with optional back navigation
- Uses `useNavigate()` for back button

**KitPart** (`src/components/KitPart.tsx`)
```typescript
interface KitPartProps {
  partName: string;
  quantity: number;
  location: string;
  status: "in-stock" | "low-stock" | "missing";
  isScanned?: boolean;
}
```
- Displays individual kit part information
- Local state for manual "found" marking
- Integrates StatusIndicator component
- Conditional styling based on scan/found status

**ScanPart** (`src/components/ScanPart.tsx`)
```typescript
interface ScanPartProps {
  onScan: (partId: string) => void;
}
```
- Draggable floating scan button
- Advanced mouse event handling
- Position tracking with refs
- Event listener cleanup in useEffect

**StatusIndicator** (`src/components/StatusIndicator.tsx`)
```typescript
type StatusType = "in-stock" | "low-stock" | "missing";
interface StatusIndicatorProps {
  status: StatusType;
  className?: string;
}
```
- Pure presentational component
- Color-coded visual indicators

### Component Development Guidelines

1. **Always define TypeScript interfaces** for props
2. **Use functional components** with hooks
3. **Destructure props** in function signature
4. **Co-locate types** with components (no separate types directory)
5. **Use `cn()` utility** for className management
6. **Import icons** from lucide-react
7. **Follow shadcn/ui patterns** for consistency
8. **Use forwardRef** when ref access is needed

---

## TypeScript Configuration

### Compiler Settings

**Lenient Configuration for Rapid Prototyping:**
- `strict: false` - Not using strict mode
- `noImplicitAny: false` - Allows implicit any
- `noUnusedLocals: false` - No warnings for unused variables
- `noUnusedParameters: false` - No warnings for unused params
- `strictNullChecks: false` - Null checks disabled
- `allowJs: true` - JavaScript files allowed
- `skipLibCheck: true` - Skip library type checking

**Path Aliases:**
```typescript
"@/*": ["./src/*"]
```

**Usage:**
```typescript
import { Button } from "@/components/ui/button";
import { cn } from "@/lib/utils";
```

### Type Definition Patterns

**Co-located with Components:**
```typescript
// Define interfaces in the same file
interface ComponentProps {
  // props
}

export function Component({ ...props }: ComponentProps) {
  // implementation
}
```

**Common Type Patterns:**
```typescript
// Status types
type Status = "in-stock" | "low-stock" | "missing";

// Optional props
interface Props {
  required: string;
  optional?: boolean;
}

// Callback props
interface Props {
  onAction: (id: string) => void;
}
```

---

## Development Workflow

### Package Manager

**Primary: Bun** (bun.lockb present)

**Common Commands:**
```bash
# Install dependencies
bun install

# Start dev server (http://[::]:8080)
bun run dev

# Build for production
bun run build

# Build for development
bun run build:dev

# Run linter
bun run lint

# Preview production build
bun run preview
```

**Fallback: npm** (package-lock.json also present)

### Development Server

**Configuration:** `vite.config.ts`
- **Host:** `::` (all interfaces)
- **Port:** 8080
- **HMR:** Enabled via React SWC plugin
- **Lovable tagger:** Enabled in development mode only

### Adding New Features

**Step 1: Plan the Feature**
- Determine if it's a new page, component, or enhancement
- Identify required state management
- Consider navigation flow impact

**Step 2: Create Page (if needed)**
```typescript
// src/pages/NewFeatureScreen.tsx
import { AppHeader } from "@/components/AppHeader";
import { Button } from "@/components/ui/button";
import { useNavigate } from "react-router-dom";

export default function NewFeatureScreen() {
  const navigate = useNavigate();

  return (
    <div className="min-h-screen bg-gray-50">
      <AppHeader title="New Feature" showBackButton />
      <div className="p-4">
        {/* Content */}
      </div>
    </div>
  );
}
```

**Step 3: Add Route**
```typescript
// src/App.tsx
import NewFeatureScreen from "@/pages/NewFeatureScreen";

// In Routes:
<Route path="/new-feature" element={<NewFeatureScreen />} />
```

**Step 4: Create Components (if needed)**
```typescript
// src/components/NewComponent.tsx
interface NewComponentProps {
  // props
}

export function NewComponent({ ...props }: NewComponentProps) {
  // implementation
}
```

**Step 5: Add Navigation**
```typescript
// From any page:
import { useNavigate } from "react-router-dom";

const navigate = useNavigate();
navigate('/new-feature');
```

### Adding shadcn/ui Components

**Install new components:**
```bash
npx shadcn@latest add [component-name]
```

**Example:**
```bash
npx shadcn@latest add alert
```

**Configuration:** `components.json`
```json
{
  "style": "default",
  "tailwind": {
    "config": "tailwind.config.ts",
    "css": "src/index.css",
    "baseColor": "slate",
    "cssVariables": true
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils"
  }
}
```

---

## Data & API Integration

### Current State: Mock Data

**Pattern: Hardcoded Arrays in Components**

```typescript
// Example from KitChecklistScreen.tsx
const partsData = [
  {
    id: 1,
    partName: "Bracket 232-A",
    quantity: 2,
    location: "Bin A3, Row 2",
    status: "in-stock" as const,
  },
  // ... more parts
];
```

### Future Backend Integration

**TanStack Query is Pre-configured:**

```typescript
// App.tsx already has:
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
const queryClient = new QueryClient();

// Ready for queries like:
const { data, isLoading } = useQuery({
  queryKey: ['kits', kitId],
  queryFn: () => fetchKit(kitId),
});
```

**Recommended Integration Points:**

1. **Kit Data API:**
   ```typescript
   // Fetch kit details and parts list
   GET /api/kits/:kitId
   ```

2. **Part Search API:**
   ```typescript
   // AI-powered part search
   POST /api/parts/search
   Body: { query: string, kitId: string }
   ```

3. **Barcode Scanning:**
   ```typescript
   // Verify scanned part
   POST /api/parts/scan
   Body: { barcode: string, kitId: string }
   ```

4. **Photo Upload:**
   ```typescript
   // Upload verification photo
   POST /api/kits/:kitId/verify
   Body: FormData with photo
   ```

5. **Kit Completion:**
   ```typescript
   // Mark kit as complete
   POST /api/kits/:kitId/complete
   ```

### Environment Variables

**Not currently configured**

**To add:**
```bash
# Create .env file
VITE_API_BASE_URL=https://api.example.com
VITE_API_KEY=your_api_key
```

**Usage:**
```typescript
const apiUrl = import.meta.env.VITE_API_BASE_URL;
```

---

## Code Conventions

### File Naming

- **Components:** PascalCase (`AppHeader.tsx`, `KitPart.tsx`)
- **Pages:** PascalCase with "Screen" suffix (`NotificationScreen.tsx`)
- **Hooks:** kebab-case with "use-" prefix (`use-mobile.tsx`, `use-toast.ts`)
- **Utilities:** kebab-case (`utils.ts`)
- **Config files:** kebab-case (`vite.config.ts`)

### Import Organization

**Recommended order:**
```typescript
// 1. React and third-party libraries
import { useState } from "react";
import { useNavigate } from "react-router-dom";

// 2. UI components
import { Button } from "@/components/ui/button";
import { Card } from "@/components/ui/card";

// 3. Custom components
import { AppHeader } from "@/components/AppHeader";

// 4. Hooks
import { useToast } from "@/hooks/use-toast";

// 5. Utils
import { cn } from "@/lib/utils";

// 6. Icons
import { Package, Check } from "lucide-react";
```

### Component Structure

**Recommended pattern:**
```typescript
// 1. Imports
import { useState } from "react";
import { Button } from "@/components/ui/button";

// 2. Type definitions
interface ComponentProps {
  title: string;
  onAction?: () => void;
}

// 3. Component definition
export function Component({ title, onAction }: ComponentProps) {
  // 4. Hooks (at top of component)
  const [state, setState] = useState(false);
  const navigate = useNavigate();

  // 5. Event handlers
  const handleClick = () => {
    setState(true);
    onAction?.();
  };

  // 6. Render
  return (
    <div>
      <h1>{title}</h1>
      <Button onClick={handleClick}>Action</Button>
    </div>
  );
}
```

### Naming Conventions

**Variables & Functions:**
- camelCase for variables and functions
- Descriptive names (avoid abbreviations)
- Boolean variables start with `is`, `has`, `should`
  ```typescript
  const isScanned = true;
  const hasPermission = false;
  const shouldShowButton = true;
  ```

**Constants:**
- UPPER_SNAKE_CASE for true constants
- camelCase for configuration objects
  ```typescript
  const MAX_PARTS = 100;
  const apiConfig = { baseUrl: '...' };
  ```

**Event Handlers:**
- Prefix with `handle` or `on`
  ```typescript
  const handleClick = () => { };
  const onSubmit = () => { };
  ```

---

## Important Gotchas & Best Practices

### 1. Lovable Platform Integration

**This is a Lovable.dev project:**
- Changes pushed to git are auto-synced to Lovable
- Changes made in Lovable are auto-committed to git
- `lovable-tagger` plugin is enabled in dev mode
- Don't remove Lovable-related scripts in index.html

### 2. TypeScript Leniency

**The project uses lenient TypeScript settings:**
- Implicit `any` is allowed
- Unused variables don't cause errors
- Null checks are disabled
- **Be extra careful with type safety**
- Consider adding types even though not required

### 3. CSS Custom Properties

**Many colors use CSS variables:**
```typescript
// Don't use arbitrary Tailwind colors directly
<div className="bg-blue-500" /> // ❌ May not match design system

// Use semantic variables instead
<div className="bg-inventory-green" /> // ✅ Uses custom palette
```

### 4. Touch Target Sizing

**Factory-optimized for glove-wearing workers:**
- Minimum 44px touch targets (use `.factory-button` class)
- Large font sizes (don't make text smaller)
- High contrast colors (maintain accessibility)

### 5. Navigation State

**No persistent state across navigation:**
- State is reset when navigating to new pages
- Use URL params or query strings for passing data
- Consider adding global state for production

### 6. Path Aliases

**Always use `@/` prefix for imports:**
```typescript
// ❌ Relative imports
import { Button } from "../../components/ui/button";

// ✅ Absolute imports with alias
import { Button } from "@/components/ui/button";
```

### 7. Component Variants

**shadcn/ui components use variants:**
```typescript
<Button variant="default" size="lg">Click</Button>
<Button variant="destructive">Delete</Button>
<Button variant="outline">Cancel</Button>
```

**Check component files for available variants**

### 8. Toast Notifications

**Two toast systems available:**
```typescript
// Option 1: useToast hook (shadcn/ui)
import { useToast } from "@/hooks/use-toast";
const { toast } = useToast();
toast({ title: "Success", description: "..." });

// Option 2: Sonner (simpler)
import { toast } from "sonner";
toast.success("Success message");
```

### 9. Accessibility

**Always include:**
- ARIA labels for icon buttons
- Alt text for images
- Proper heading hierarchy
- Keyboard navigation support

### 10. ESLint Configuration

**Unused variables don't error:**
- Clean up unused imports manually
- Run `bun run lint` to check for other issues
- ESLint config is lenient for rapid prototyping

---

## Testing & Quality

### Current State

**No testing framework configured**

### Recommended Additions

**For production, consider adding:**

1. **Vitest** - Unit testing
```bash
bun add -d vitest @testing-library/react @testing-library/jest-dom
```

2. **Playwright** - E2E testing
```bash
bun add -d @playwright/test
```

3. **Type checking in CI:**
```bash
tsc --noEmit
```

### Manual Testing Checklist

**Before committing changes:**
- [ ] Test in Chrome/Safari/Firefox
- [ ] Test on mobile viewport (factory workers use tablets)
- [ ] Test touch interactions (hover states may not work)
- [ ] Verify navigation flow
- [ ] Check console for errors
- [ ] Test with dark mode (if applicable)
- [ ] Verify accessibility (keyboard navigation)

---

## Git Workflow

### Branch Strategy

**Development Branch:** `claude/claude-md-mirr2122l0kb3tv6-01QoDPdp52YK9GMLtaLvMBXE`

**Branch Naming Convention:**
- Feature branches: `claude/*` prefix required
- Must end with matching session ID
- Push failures with 403 indicate branch name issues

### Common Git Operations

**Pushing changes:**
```bash
git add .
git commit -m "feat: Add new feature"
git push -u origin claude/claude-md-mirr2122l0kb3tv6-01QoDPdp52YK9GMLtaLvMBXE
```

**If network failures occur:**
- Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

**Fetching updates:**
```bash
git fetch origin claude/claude-md-mirr2122l0kb3tv6-01QoDPdp52YK9GMLtaLvMBXE
git pull origin claude/claude-md-mirr2122l0kb3tv6-01QoDPdp52YK9GMLtaLvMBXE
```

### Commit Message Conventions

**Format:** `<type>: <description>`

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `refactor:` - Code refactoring
- `style:` - Styling changes
- `docs:` - Documentation updates
- `chore:` - Maintenance tasks

**Examples:**
```bash
git commit -m "feat: Add barcode scanning functionality"
git commit -m "fix: Resolve navigation issue on iOS"
git commit -m "style: Improve mobile responsive design"
```

### Recent Commits

```
ea88d8b feat: Make Scan Part button a floating, draggable icon
17ca72a feat: Add kit scanning functionality
8ba47dd feat: Apply general settings and UX tips
18b466f Fix: Update banner colors
eee1c16 feat: Implement kitting UX prototype screens
```

---

## Quick Reference

### File Locations Cheat Sheet

| Task | File Location |
|------|--------------|
| Add new page | `src/pages/NewScreen.tsx` |
| Add route | `src/App.tsx` |
| Add component | `src/components/ComponentName.tsx` |
| Add custom hook | `src/hooks/use-hook-name.tsx` |
| Modify colors | `tailwind.config.ts` + `src/index.css` |
| Add utility | `src/lib/utils.ts` |
| Global styles | `src/index.css` |
| Install UI component | `npx shadcn@latest add [name]` |
| Dev server config | `vite.config.ts` |
| TypeScript config | `tsconfig.json` |

### Common Code Snippets

**New Page Template:**
```typescript
import { AppHeader } from "@/components/AppHeader";
import { Button } from "@/components/ui/button";
import { useNavigate } from "react-router-dom";

export default function ScreenName() {
  const navigate = useNavigate();

  return (
    <div className="min-h-screen bg-gray-50">
      <AppHeader title="Screen Title" showBackButton />
      <main className="p-4">
        {/* Content */}
      </main>
    </div>
  );
}
```

**Status-based styling:**
```typescript
const statusStyles = {
  "in-stock": "bg-inventory-green text-white",
  "low-stock": "bg-inventory-yellow text-black",
  "missing": "bg-inventory-red text-white",
};

<div className={cn("px-3 py-1 rounded", statusStyles[status])} />
```

**Navigation:**
```typescript
const navigate = useNavigate();

// Navigate forward
navigate('/kit-checklist');

// Navigate back
navigate(-1);

// Navigate with state
navigate('/details', { state: { id: 123 } });
```

**Toast notification:**
```typescript
import { toast } from "sonner";

toast.success("Part scanned successfully!");
toast.error("Scan failed");
toast.loading("Processing...");
```

---

## Resources & Documentation

### Official Documentation
- **React:** https://react.dev/
- **TypeScript:** https://www.typescriptlang.org/docs/
- **Vite:** https://vitejs.dev/guide/
- **React Router:** https://reactrouter.com/
- **Tailwind CSS:** https://tailwindcss.com/docs
- **shadcn/ui:** https://ui.shadcn.com/
- **Radix UI:** https://www.radix-ui.com/
- **Lucide Icons:** https://lucide.dev/icons
- **TanStack Query:** https://tanstack.com/query/latest

### Project-Specific Resources
- **Lovable Project:** https://lovable.dev/projects/5970398d-3ca9-4b46-8971-70d6e7c30669
- **Project README:** `/home/user/kit-smart-flow/README.md`

---

## Troubleshooting

### Common Issues

**1. Import errors with `@/` prefix**
```bash
# Solution: Check tsconfig.json has path aliases configured
# Restart VS Code/IDE after changes
```

**2. Tailwind classes not applying**
```bash
# Solution: Check tailwind.config.ts content paths
# Ensure file is in src/ directory
# Restart dev server
```

**3. Component not found after adding with shadcn**
```bash
# Solution: Check components.json aliases
# Verify component was added to src/components/ui/
# Check import path matches alias configuration
```

**4. Type errors in lenient config**
```bash
# This is expected - TypeScript is configured leniently
# Add types manually for better DX:
const value: string = "example";
```

**5. Hot reload not working**
```bash
# Solution: Check vite.config.ts has react plugin
# Restart dev server
# Clear browser cache
```

---

## AI Assistant Guidelines

### When working on this codebase:

1. **Always read files before modifying** - Don't propose changes to code you haven't seen
2. **Maintain the factory-optimized UX** - Large touch targets, high contrast, readable fonts
3. **Use existing patterns** - Follow the conventions established in the codebase
4. **Prefer shadcn/ui components** - Don't recreate components that already exist
5. **Keep it simple** - This is a prototype; avoid over-engineering
6. **Test navigation flows** - Ensure the linear workflow remains intuitive
7. **Consider mobile-first** - Factory workers use tablets and mobile devices
8. **Maintain accessibility** - WCAG 2.1 AA standards minimum
9. **Use TypeScript** - Even though it's lenient, add types for clarity
10. **Document major changes** - Update this file when architecture changes

### Before making changes:

- [ ] Understand the current workflow and how changes affect it
- [ ] Check if similar functionality already exists
- [ ] Consider backward compatibility
- [ ] Plan for future backend integration
- [ ] Think about mobile/touch usability
- [ ] Verify accessibility implications

### After making changes:

- [ ] Test in browser (Chrome + Safari minimum)
- [ ] Check mobile viewport
- [ ] Verify no console errors
- [ ] Ensure linting passes
- [ ] Update CLAUDE.md if needed
- [ ] Commit with descriptive message
- [ ] Push to correct branch

---

**End of CLAUDE.md** | Last updated: 2025-12-04
