# AI-Powered Workout Logger Design Guidelines

## Design Approach
**Reference-Based Approach:** Drawing inspiration from GymStreak (provided references), Nike Training Club, Strong, and Fitbod. This fitness tracking app balances utility with motivational visual design, prioritizing quick data entry and glanceable progress insights.

## Core Design Principles
1. **Mobile-First Dominance:** Every interface element optimized for thumb-friendly interaction
2. **Information Density with Breathing Room:** Pack data without overwhelming
3. **Immediate Feedback:** Visual confirmation for every logged action
4. **Motivational Progression:** Celebrate achievements through visual hierarchy

---

## Typography System

**Primary Font:** Inter or DM Sans via Google Fonts
**Secondary Font:** SF Pro Display fallback for iOS-native feel

### Hierarchy:
- **Hero Numbers:** 48px-72px, font-weight: 700 (workout stats, PRs)
- **Section Headers:** 24px-32px, font-weight: 600
- **Card Titles:** 18px-20px, font-weight: 600
- **Body Text:** 14px-16px, font-weight: 400
- **Metadata/Labels:** 12px-14px, font-weight: 500, uppercase tracking
- **Button Text:** 16px, font-weight: 600

---

## Layout System

**Spacing Primitives:** Tailwind units of 2, 4, 6, 8, 12, 16
- Micro spacing (between elements): p-2, gap-2
- Component padding: p-4, p-6
- Section spacing: py-8, py-12
- Major divisions: mt-16, mb-16

**Container Strategy:**
- Max width: max-w-2xl (optimal for mobile-first)
- Side gutters: px-4 mobile, px-6 desktop
- Bottom navigation clearance: pb-24 on scrollable content

---

## Navigation Structure

### Bottom Tab Bar (Fixed)
- 5 primary tabs: Dashboard, Workouts, Progress, Nutrition, Profile
- Icon + label combination
- Active state: elevated visual treatment
- Height: h-20 with safe-area padding
- Backdrop blur effect for content scrolling beneath

### Top App Bar (Context-Dependent)
- Height: h-16
- Left: Back/Menu icon
- Center: Page title (16px, semibold)
- Right: Action icons (notifications, settings)
- Sticky positioning for scrolling contexts

---

## Component Library

### 1. Workout Cards
**Structure:**
- Rounded corners: rounded-2xl
- Padding: p-6
- Shadow: subtle elevation
- Stacked layout: Exercise name → Sets/Reps → Weight → Progress indicator

**Interactive States:**
- Swipe-to-delete pattern
- Tap to expand for exercise history
- Long-press for quick actions menu

### 2. Stats Dashboard Cards
**Grid Layout:** 2-column grid (grid-cols-2 gap-4)
- **Metric Card:** Icon top-left → Large number center → Label + trend arrow bottom
- Compact height: min-h-32
- Quick-scan design: number dominates visual hierarchy

### 3. Exercise Logging Interface
**Tabular Set Entry:**
- Sticky header: Set | Reps | Weight | ✓
- Row height: h-14 for easy tapping
- Increment/decrement buttons: w-10 h-10
- Completed sets: strikethrough + opacity-60
- Add set button: full-width, dashed border

### 4. Progress Charts
**Chart Container:**
- Aspect ratio: aspect-[16/10]
- Padding: p-4
- Use Chart.js or Recharts library
- **Chart Types:** Line graphs (strength progression), bar charts (volume), pie charts (muscle group distribution)

### 5. Body Diagram Selector
**Interactive SVG/Canvas:**
- Full-width responsive
- Muscle groups: tappable regions with hover states
- Selected muscles: highlighted treatment
- Injured muscles: distinct visual indicator
- Legend below diagram

### 6. AI Insight Cards
**Notification-Style Cards:**
- Full-width with left accent border (w-1)
- Icon + headline + description layout
- Actionable buttons inline
- Dismissible with swipe gesture
- Stacked vertically: space-y-4

### 7. Onboarding Flow
**Full-Screen Steps:**
- Vertical centering: min-h-screen flex flex-col justify-center
- Large icons: w-24 h-24
- Progressive disclosure: one choice per screen
- Button placement: fixed bottom with gradient fade background

### 8. Input Components
**Text Inputs:**
- Height: h-12
- Rounded: rounded-xl
- Focus ring: ring-2 offset treatment
- Label: floating or top-aligned

**Number Inputs (Weight/Reps):**
- Segmented control style
- Large touch targets: min-h-12
- +/- buttons flanking numeric display

**Toggle Switches:**
- iOS-style: rounded-full, smooth transition
- Size: w-12 h-6

---

## Screen Layouts

### Dashboard (Home)
1. **Welcome Header:** User name + streak counter (h-20)
2. **AI Insight Banner:** Prominent recommendation card (if applicable)
3. **Today's Workout Card:** Large featured card with "Start Workout" CTA
4. **Quick Stats Grid:** 2x2 grid (workouts this week, total volume, PRs, calories)
5. **Recent Activity List:** Last 3-5 workouts as condensed cards
6. **Bottom spacing:** pb-24 for nav clearance

### Active Workout Screen
1. **Timer Bar:** Fixed top, exercise name + elapsed time
2. **Exercise Image/Demo:** Optional visual reference (aspect-[4/3], rounded-2xl)
3. **Set Logger Table:** Primary interaction area
4. **Previous Performance:** Collapsed accordion showing last session data
5. **Floating Action Button:** "Next Exercise" (bottom-right, z-50)

### Progress Screen
1. **Time Range Selector:** Horizontal scroll tabs (7D, 1M, 3M, 1Y, All)
2. **Primary Chart:** Full-width strength curve or volume trend
3. **Personal Records Grid:** Highlight cards for major lifts (grid-cols-1 md:grid-cols-2)
4. **Achievement Badges:** Horizontal scroll of unlocked milestones
5. **Muscle Group Heatmap:** Body diagram with intensity visualization

### Nutrition Tracker
1. **Daily Summary Ring:** Circular progress for calories (large, centered)
2. **Macro Breakdown:** 3-column grid (Carbs | Protein | Fat) with ring charts
3. **Meal Log Cards:** Breakfast/Lunch/Dinner/Snacks sections
4. **Quick Add Button:** Floating bottom-right

### Profile/Settings
1. **User Info Card:** Avatar + name + bio (rounded-3xl, p-6)
2. **Stats Overview:** Compact metric grid
3. **Settings List:** Grouped sections with dividers (Preferences, Notifications, Account)
4. **Danger Zone:** Distinct spacing at bottom

---

## Animations (Minimal, Purposeful)
- **Transitions:** 200ms ease for state changes
- **Page Transitions:** Slide animations (transform-gpu)
- **Success Feedback:** Scale pulse on logged sets (scale-105 → scale-100)
- **Loading States:** Skeleton screens, not spinners
- **Chart Animations:** Stagger entry on mount

---

## Iconography
**Library:** Heroicons (outline for inactive, solid for active states)
- Navigation icons: w-6 h-6
- Action buttons: w-5 h-5
- Inline indicators: w-4 h-4

---

## Images
**No large hero images.** This is a utility-first app.

**Functional Images:**
- Exercise demonstration thumbnails: aspect-[4/3], rounded-xl, within workout cards
- User avatar: rounded-full, w-16 h-16 (profile), w-10 h-10 (inline)
- Achievement badges: w-12 h-12, png/svg illustrations

---

## Accessibility
- Minimum touch target: 44x44px
- Form labels always visible (no placeholder-only inputs)
- Chart data tables as fallback for screen readers
- Focus indicators: ring-2 with offset
- Semantic HTML: proper heading hierarchy, ARIA labels on interactive SVG regions