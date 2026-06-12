# Research: sources/cmake/Source/cmPathResolver.cxx

- Purpose: Implements the full path-resolution state machine behind `cm::PathResolver`, including root classification, component collapsing, optional symlink resolution, and platform-specific case normalization.
- Important APIs/data structures: Internal enums model `ActualCase`, `Symlinks`, `Existence`, and `Root`; `Control` carries continue/restart/error outcomes; `ImplBase` and `Impl<Policy>` manage the mutable path buffer `P`, symlink depth, and resolution steps.
- Control flow: `Resolver::Resolve` normalizes slashes, repeatedly runs `ResolvePath`, resolves relative or drive-relative roots, iterates each component, removes empty/`.` segments, handles `..` with lazy/eager symlink checks, optionally rewrites actual case via `ReadName`, and restarts whenever a symlink target changes the root interpretation.
- Dependencies: Uses `cmsys::Status`, `cm::optional`, platform APIs on Windows, and the injected `System` virtual methods for all filesystem observations.
- Integration points: Supplies the reusable implementation for the four exported resolver policies and can be paired with mock filesystems in tests.
- Risks: The algorithm is intentionally imperative and restart-heavy; mistakes in slash indexing or symlink replacement can corrupt partially resolved paths, and existence-required modes surface host-specific filesystem behavior directly.
- Test/build signals: High-value tests are symlink loop detection (`ELOOP` via `MAX_SYMBOLIC_LINKS`), root-relative Windows paths, case normalization on macOS/Windows, and divergence between `LogicalPath`, `RealPath`, `CasePath`, and `NaivePath`.
