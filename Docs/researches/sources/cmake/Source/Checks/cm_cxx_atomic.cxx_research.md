# Research: sources/cmake/Source/Checks/cm_cxx_atomic.cxx

## Purpose
Provides the common atomic-operation probe source used to check whether `std::atomic<long long>` works without or with an extra atomic library.

## Important APIs/Data Structures
- The only substantive operation is `std::atomic<long long>(0).load()` in `main()`.

## Control Flow
- Compilation and linkage of this simple atomic load determine whether the toolchain has built-in support or needs extra library help.

## Dependencies
- Depends on `<atomic>` and the platform’s ability to link the required atomic runtime support.

## Integration Points
- Included directly by `cm_cxx_atomic_builtin.cxx` and `cm_cxx_atomic_lib.cxx`, which let the higher-level check reuse the same source under different link assumptions.

## Risks
- This checks a narrow atomic use case and may not capture all atomic ABI/runtime edge cases.
- Link behavior can differ across architectures and libstdc++/libatomic configurations.

## Test/Build Signals
- Signal is compile/link success in the outer feature checks.
