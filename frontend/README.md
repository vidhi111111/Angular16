# Jeebly Rider Management System – Frontend

This folder contains the frontend of the **Jeebly Rider Management System (RMS)**. The application is built with **Angular 16**, **TypeScript 5.1**, and **Bootstrap 5**, using a standalone-component architecture. It provides the interface for managing delivery orders, riders, dashboards, and user profile/security settings (with English / Arabic RTL support).

---

## Tech Stack

| Technology | Version | Purpose |
| :--- | :--- | :--- |
| **Angular** | `^16.2.12` | Frontend framework (Standalone Components) |
| **Angular CLI** | `^16.2.16` | Build, serve, and scaffolding tool |
| **TypeScript** | `~5.1.6` | Application development |
| **Node.js** | `18.x LTS (>=18.10.0)` | Recommended JavaScript runtime |
| **Zone.js** | `~0.13.3` | Change detection execution context |
| **RxJS** | `~7.8.1` | Asynchronous operations and Observables |
| **Bootstrap** | `^5.3.8` | Responsive grid and UI styling |
| **SheetJS (`xlsx`)** | `^0.18.5` | Lazy-loaded Excel (`.xlsx`) order report export |

The complete dependency list and exact version details are available in `package.json`.

---

## Angular 16 Compatibility Requirements

Before setting up the project, make sure your environment matches Angular 16's supported versions:

| Tool / Package | Supported Versions for Angular 16 | Recommended for This Project |
| :--- | :--- | :--- |
| **Node.js** | `^16.14.0` or `>=18.10.0` (Node 14 is not supported) | **Node.js 18 LTS** (e.g., `v18.18.0` or `v18.19+`) |
| **TypeScript** | `>=4.9.3 <5.2.0` | `~5.1.6` (5.1.x) |
| **Zone.js** | `~0.13.0` | `~0.13.3` |
| **RxJS** | `^6.5.3` or `^7.4.0` | `~7.8.1` |

---

## Project Structure

```text
frontend/
├── src/
│   ├── app/
│   │   ├── core/
│   │   │   ├── guards/          # Functional authGuard (CanActivateFn)
│   │   │   ├── interceptors/    # Functional authInterceptor (HttpInterceptorFn)
│   │   │   └── services/        # Auth, Dashboard, Order, Rider, Profile, Language services
│   │   ├── layout/              # Header, collapsible Sidebar, and application shell
│   │   ├── pages/               # Lazy-loaded standalone pages:
│   │   │                        #   login, register, dashboard, orders, riders,
│   │   │                        #   rider-form, profile, change-password
│   │   ├── shared/              # Reusable standalone components (breadcrumb, toast)
│   │   ├── app.component.*      # Root standalone component
│   │   └── app.routes.ts        # Lazy-loaded route definitions
│   ├── assets/                  # Logos and static images
│   ├── environments/            # Environment API URL configuration
│   ├── index.html
│   ├── main.ts                  # Standalone bootstrapApplication() + provideHttpClient()
│   ├── polyfills.ts             # Zone.js import
│   └── styles.css               # Global styles & RTL rules
├── angular.json                 # Angular CLI build, serve, optimization, and budgets
├── package.json
├── package-lock.json
├── tsconfig.json                # ES2022 + TypeScript 5.1 configuration
└── tsconfig.app.json
```

---

## Prerequisites

Make sure the following tools are installed:

- **Node.js 18 LTS** (`v18.13.0` or newer `18.x` recommended; `v16.14.0+` also works).
- **npm** (included with Node.js).
- **Git**.

Check your installed versions:

```bash
node -v
npm -v
```

### Node.js Version Setup (Windows with NVM)

If you already have Node.js `18.10.0+` installed, you can skip this section.

1. If you have a standalone Node.js installation, uninstall it first to avoid `PATH` conflicts.
2. Download and install NVM for Windows from the [official releases page](https://github.com/coreybutler/nvm-windows/releases).
3. Close and reopen Command Prompt or PowerShell.
4. Confirm NVM is installed:
   ```bash
   nvm version
   ```
5. Install and activate Node.js 18 LTS (for example `18.19.1`):
   ```bash
   nvm install 18.19.1
   nvm use 18.19.1
   ```
6. Verify the active versions:
   ```bash
   node -v
   npm -v
   ```

> **Note:** If `nvm use` gives a permission error on Windows, run the terminal as Administrator.

---

## Local Setup & Running the Project

### 1. Navigate to the `frontend` folder

```bash
cd frontend
```

### 2. Install dependencies

```bash
npm install
```

Or, to install the exact locked dependency versions from `package-lock.json`:

```bash
npm ci
```

### 3. Verify the backend API URL

Open `src/environments/environment.ts` and confirm `apiUrl` points to your deployed or local backend:

```ts
export const environment = {
  production: false,
  apiUrl: 'https://rider-management-jeebly-backend.onrender.com'
};
```

### 4. Start the development server

```bash
npm start
```

*(On Windows PowerShell, if `npm.ps1` is blocked by execution policy, use `npm.cmd start` or `npx ng serve`.)*

Once compiled, open **http://localhost:4200/** in your browser. Press `Ctrl + C` to stop the server.

### 5. Build for production

```bash
npm run build -- --configuration production
```

The optimized production build output is generated inside `dist/angular14-register/`.

---

## How This Project Was Upgraded (Angular 14 → Angular 16)

Angular recommends upgrading one major version at a time (**14 → 15 → 16**) rather than skipping versions, so that Angular CLI migration schematics can automatically update configuration files and code at each step.

### Step 1: Switch to a Supported Node.js Version

Ensure a clean Git working directory and activate Node.js 18 LTS (`>=18.10.0`), which supports Angular 14.2, 15, and 16:

```bash
git status
nvm use 18.19.1
node -v
```

### Step 2: Upgrade from Angular 14 to Angular 15

```bash
npx @angular/cli@15 update @angular/core@15 @angular/cli@15
npm run build
git add .
git commit -m "chore: upgrade Angular from version 14 to 15"
```

### Step 3: Upgrade from Angular 15 to Angular 16

```bash
npx @angular/cli@16 update @angular/core@16 @angular/cli@16
```

### Step 4: Align Supporting Packages & Clean Install

Align TypeScript (`5.1.x`), RxJS (`7.8.x`), Zone.js (`0.13.x`), and Node type definitions, then regenerate `package-lock.json` cleanly:

```bash
npm install rxjs@~7.8.1 zone.js@~0.13.3 tslib@^2.6.2
npm install --save-dev typescript@~5.1.6 @types/node@^18.18.0
npm run build -- --configuration production
```

---

### Before vs. After (Angular 14 vs. Angular 16)

| Area | Angular 14 (Before) | Angular 16 (After) | File(s) |
| :--- | :--- | :--- | :--- |
| **Angular Core & CLI** | `@angular/* ~14.2.0`, `@angular/cli ~14.2.13` | `@angular/* ^16.2.12`, `@angular/cli ^16.2.16` | `package.json` |
| **TypeScript / RxJS / Zone.js** | TS `~4.7.4`, RxJS `~7.5.0`, Zone `~0.11.4`, `@types/node ^16.18.126` | TS `~5.1.6`, RxJS `~7.8.1`, Zone `~0.13.3`, `@types/node ^18.18.0` | `package.json` |
| **Route Guard** | Class-based `AuthGuard` (`implements CanActivate`) with `constructor` DI | Functional `authGuard: CanActivateFn` using `inject()` | `src/app/core/guards/auth.guard.ts`, `src/app/app.routes.ts` |
| **HTTP Interceptor & Client** | Class-based `AuthInterceptor` + `importProvidersFrom(HttpClientModule)` + `HTTP_INTERCEPTORS` | Functional `authInterceptor: HttpInterceptorFn` + `provideHttpClient(withInterceptors([authInterceptor]))` | `src/app/core/interceptors/auth.interceptor.ts`, `src/main.ts` |
| **Router Subscription Cleanup** | Unmanaged `router.events.subscribe(...)` | Auto-cleaned with `takeUntilDestroyed()` (`@angular/core/rxjs-interop`) | `src/app/shared/breadcrumb/breadcrumb.component.ts` |
| **Excel Export (`xlsx`)** | Static `import * as XLSX from 'xlsx'` (bundled into Orders page) | Dynamic `import('xlsx')` (loaded only when exporting `.xlsx`, saving ~413 kB) | `src/app/pages/orders/orders.component.ts` |
| **Production Optimization** | `optimization: false`, `buildOptimizer: false`, `defaultProject` present | `optimization` (`scripts`, `styles.minify`, `inlineCritical`) & `buildOptimizer: true`, `defaultProject` removed | `angular.json` |
| **Bootstrap JS** | `bootstrap.bundle.min.js` loaded globally (unused) | Removed unused `bootstrap.bundle.min.js` from `scripts` (Bootstrap CSS kept) | `angular.json` |
| **Lockfile Size** | Legacy `package-lock.json` (~792 KB) | Cleanly regenerated `package-lock.json` (~486 KB) | `package-lock.json` |

### Key Migration Details

1. **Updated Core Dependencies (`package.json`)**:
   - Upgraded `@angular/*` packages from `~14.2.0` to `^16.2.12`.
   - Upgraded `@angular/cli` and `@angular-devkit/build-angular` from `~14.2.13` to `^16.2.16`.
   - Aligned `typescript` to `~5.1.6`, `rxjs` to `~7.8.1`, `zone.js` to `~0.13.3`, `tslib` to `^2.6.2`, and `@types/node` to `^18.18.0`.
   - Regenerated `package-lock.json` cleanly (reducing lockfile size from ~792 KB to ~486 KB).

2. **Modernized Guards, Interceptors & Lifecycle Cleanup**:
   - **`src/app/core/guards/auth.guard.ts`**: Migrated deprecated class-based `CanActivate` guard to Angular 16's functional `authGuard` (`CanActivateFn`) using `inject()`.
   - **`src/app/core/interceptors/auth.interceptor.ts` & `src/main.ts`**: Migrated class-based `AuthInterceptor` + `HttpClientModule` to functional `authInterceptor` (`HttpInterceptorFn`) with `provideHttpClient(withInterceptors([authInterceptor]))`.
   - **`src/app/shared/breadcrumb/breadcrumb.component.ts`**: Added `takeUntilDestroyed()` from `@angular/core/rxjs-interop` to automatically clean up router event subscriptions.

3. **Build & Bundle Optimizations (`angular.json` & `orders.component.ts`)**:
   - **Dynamic `xlsx` Import**: Replaced static `import * as XLSX from 'xlsx'` in `OrdersComponent` with on-demand `import('xlsx')`, moving ~413 kB raw (~116 kB gzipped) out of the initial/orders route bundle.
   - **Enabled Production Optimizer**: Enabled `optimization` (`scripts: true`, `styles: { minify: true, inlineCritical: true }`, `fonts: false` for offline-safe builds) and `buildOptimizer: true` in `angular.json`.
   - **Removed Unused Bootstrap JS**: Removed `bootstrap.bundle.min.js` from `angular.json` `scripts` (Bootstrap CSS is kept).
   - **Removed Deprecated Config**: Removed `defaultProject` from `angular.json`.

---

## Common Issues & Troubleshooting

### 1. Node.js Version Warning or Error
- Run `node -v` and confirm you are using **Node 18.10.0+** (recommended) or **16.14.0+**.
- If using NVM on Windows, run:
  ```bash
  nvm use 18.19.1
  ```

### 2. PowerShell Execution Policy Error (`npm.ps1 cannot be loaded`)
- If `npm` fails in PowerShell with `PSSecurityException`, run `npm.cmd` instead (e.g., `npm.cmd install`, `npm.cmd start`).

### 3. TypeScript Version or `ERESOLVE` Dependency Conflicts
- Angular 16 strictly requires `typescript >=4.9.3 <5.2.0`. Do not install `typescript@latest` (5.2+ will fail compilation).
- Always run `npm ci` or `npm install` using the versions specified in `package.json`.

### 4. API or CORS Errors
- Confirm the remote backend (`https://rider-management-jeebly-backend.onrender.com`) is awake and reachable.
- Verify `apiUrl` in `src/environments/environment.ts`.
- Ensure the backend CORS configuration allows requests from `http://localhost:4200`.






git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/vidhi111111/Angular16.git
git push -u origin main
