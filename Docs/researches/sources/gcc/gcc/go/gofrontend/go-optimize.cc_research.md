# Research: sources/gcc/gcc/go/gofrontend/go-optimize.cc

## Purpose
- `go-optimize.cc` implements the registry behind `-fgo-optimize-XXX` frontend optimization switches. It mirrors the dump-flag mechanism but supports enabling or disabling named optimization passes.

## Important APIs/Data Structures
- The file owns a global linked list rooted at internal `Go_optimize* optimizations`.
- `Go_optimize::Go_optimize(const char* name, bool enabled)` registers an optimization flag and records its default state.
- `Go_optimize::enable_by_name(const char* name, bool value)` scans the registry, applying the requested boolean value to one named pass or to all passes when the name is `"all"`.
- `go_enable_optimize(const char* name, int value)` is the exported C bridge used by driver or option-parsing code.

## Control Flow
- Frontend modules instantiate `Go_optimize` objects, which self-register during construction.
- Option handling calls `enable_by_name`, which linearly scans all registered optimizations and mutates matching `is_enabled_` flags.
- The C wrapper translates the caller's integer toggle into a boolean and returns `1` for a successful name match or `0` for an unknown option.

## Dependencies
- The implementation includes `go-system.h`, `go-c.h`, and `go-optimize.h`.
- It depends only on standard string comparison and on the registry behavior defined in the header.

## Integration Points
- Optimization-sensitive frontend passes can declare a `Go_optimize` knob and check `is_enabled()` when deciding whether to run or skip a transformation.
- This file is the command-line bridge for those local flags, analogous to how `go-dump.cc` exposes debug dump configuration.

## Risks
- Like the dump registry, this implementation is global, unordered, and unsynchronized.
- Duplicate optimization names are all updated together, which may be intentional but is not enforced or documented as a uniqueness rule.
- Unknown names simply return `0`, so callers must add their own diagnostics if they want mis-typed optimization flags to be visible.

## Test/Build Signals
- Link-time presence of `go_enable_optimize` is the main signal that option glue can reach the registry.
- Runtime validation should check default states, targeted enable/disable transitions, and the `"all"` broadcast path.
- Because this file is small and purely infrastructural, regressions are more likely to appear as ineffective command-line options than as obvious crashes.
