# Research: sources/cmake/Tests/CMakeLib/testPathResolver.cxx

## Purpose
This file validates `cm::PathResolver` behavior across multiple resolution policies and platform families. It checks root handling, normalization, working-directory resolution, symlink traversal, case normalization, drive-relative paths, and network-share behavior.

## Important APIs/Data Structures
- `MockSystem : cm::PathResolver::System`: fake filesystem backend supplying path existence, symlink targets, working directories, and case-preserving names.
- `MockSystem::Path`: stores a visible `Name` and symlink `Link`.
- `cm::PathResolver::Resolver<Policy>` instantiated with `Policies::NaivePath`, `CasePath`, `LogicalPath`, and `RealPath`.
- `cmsys::Status`, especially POSIX-style `ENOENT`/`EINVAL` signaling.
- Local macros `EXPECT_RESOLVE` and `EXPECT_ENOENT`.

## Control Flow
- Each test helper builds a synthetic filesystem in `MockSystem`, constructs a resolver with one policy, and asserts expected output for representative input paths.
- POSIX helpers cover roots, absolute paths, working-directory fallback, and symlink semantics.
- macOS-only and Windows-only helpers add case-correction and Windows drive/share rules.
- `testPathResolver` dispatches the platform-appropriate helper set through `runTests`.

## Dependencies
- `cmPathResolver.h` is the primary subject.
- `cmsys/Status.hxx` for error propagation.
- `cmSystemTools.h` is used on Windows/macOS to normalize case in the mock backend.
- `cmsys/String.h` is used on Windows for drive-letter handling.
- `testCommon.h` supplies the assertions and `runTests`.

## Integration Points
- Models how `cm::PathResolver` consumes an abstract `System` implementation rather than touching the real filesystem directly.
- Covers policy-specific behavior that higher-level path consumers depend on: preserving spelling, applying logical traversal, or chasing real symlinks.
- Encodes platform divergence explicitly through `#ifdef __APPLE__` and `#ifdef _WIN32`.

## Risks
- The mock backend only covers behaviors represented by `Paths`, `WorkDir`, and optional drive-specific working directories, so it cannot catch mismatches with real filesystem edge cases beyond that model.
- Platform-specific expectations are compiled conditionally, meaning a single build never exercises the full matrix.
- Error expectations rely on exact `ENOENT` propagation and normalized output strings, which may need updates if resolver semantics evolve.

## Test/Build Signals
- The executable reports helper names to `stdout` and returns the aggregated `runTests` result.
- Failed assertions identify a specific input/output mismatch through `ASSERT_TRUE`/`ASSERT_EQUAL`.
- Conditional compilation is itself a build signal: macOS and Windows configurations enable additional coverage paths.
