# Research: sources/ccache/unittest/test_ccache.cpp

## Purpose
This unit test file validates top-level ccache executable logic around argv splitting, compiler resolution, and compiler-type guessing.

## Important APIs/Data Structures
- The primary APIs under test are `split_argv`, `find_compiler`, and `guess_compiler` from `<ccache/ccache.hpp>`.
- Local helper `helper(...)` builds a `Context`, injects a stub `find_executable` callback, calls `find_compiler`, and returns the rewritten argument string for assertions.
- `ArgvParts`, `CompilerType`, `Context`, and `Args` are key data structures.
- The file also uses filesystem helpers and local `TestUtil::TestContext` for symlink/hardlink-based tests.

## Control Flow
Tests are organized into suites for `split_argv`, `find_compiler`, and `guess_compiler`. `split_argv` checks how ccache distinguishes config settings from compiler arguments and whether it is masquerading as a compiler. `find_compiler` verifies resolution behavior with and without configured compiler overrides, including cases where lookups should throw. `guess_compiler` first uses basename heuristics, then on non-Windows platforms builds symlink and hardlink layouts to check how ccache infers actual compiler type from filesystem relationships.

## Dependencies
It depends on ccache core headers, utility filesystem/path helpers, doctest, and local test utilities. Non-Windows subcases also require symlink and hardlink support.

## Integration Points
This file tests the command-dispatch layer that sits above lower-level compile and cache logic. It helps ensure that both direct `ccache gcc ...` invocation and masquerading-as-compiler setups resolve the intended real compiler.

## Risks
These tests are tightly coupled to the resolution heuristics and naming conventions for compilers, so changes in supported compiler aliases or lookup rules may require synchronized updates. Filesystem-link tests can also behave differently on constrained platforms.

## Test/Build Signals
This is a direct unit-test signal for executable-front-end behavior. The presence of both heuristic and filesystem-based `guess_compiler` cases indicates ccache treats compiler identification as a nontrivial, regression-prone area.
