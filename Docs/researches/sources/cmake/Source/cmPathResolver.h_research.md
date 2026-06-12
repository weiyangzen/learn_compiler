# Research: sources/cmake/Source/cmPathResolver.h

- Purpose: Declares the policy-driven path normalization framework that can resolve relative components, symlinks, on-disk casing, and existence requirements through an abstract filesystem interface.
- Important APIs/data structures: `Resolver<Policy>` exposes `Resolve`; abstract `System` supplies `ReadSymlink`, `PathExists`, `GetWorkingDirectory`, optional Windows drive working directories, and optional macOS/Windows `ReadName`; policy tags are `LogicalPath`, `RealPath`, `CasePath`, and `NaivePath`.
- Control flow: Callers choose a policy type, inject a concrete `System`, and ask the resolver to normalize one path string into an absolute canonical form or return a failing partially resolved path.
- Dependencies: Uses `cmsys::Status`, standard strings, and platform-conditional filesystem callbacks.
- Integration points: Suitable for command/path utilities and unit tests that need deterministic path normalization without directly binding to the real host filesystem.
- Risks: Semantics differ materially by policy, especially for symlink traversal and existence guarantees; misuse can silently change whether non-existent paths are accepted or whether symlinked `..` segments are collapsed correctly.
- Test/build signals: Policy-matrix tests and fake-`System` unit tests are implied by the design, particularly for Windows drive-relative paths, symlink loops, and case-preserving reads.
