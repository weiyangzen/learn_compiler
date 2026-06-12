# Research: sources/gcc/gcc/config/sh/netbsd-elf.h

## Purpose
This header adapts the SH ELF backend to NetBSD. It adds NetBSD-specific predefined macros, entry-point/linker spec wiring, profiling assembly, and a default usermode policy.

## Important APIs/Data Structures
- `SUBTARGET_EXTRA_SPECS` adds `netbsd_entry_point`.
- `TARGET_OS_CPP_BUILTINS` calls `NETBSD_OS_CPP_BUILTINS_ELF()` and defines `__NO_LEADING_UNDERSCORES__`.
- Link-spec customization uses `SUBTARGET_LINK_EMUL_SUFFIX`, `SUBTARGET_LINK_SPEC`, and `LINK_SPEC`.
- `NETBSD_ENTRY_POINT` is fixed to `__start`.
- `FUNCTION_PROFILER` emits SH assembly that jumps to `__mcount`.
- `SUBTARGET_OVERRIDE_OPTIONS` defaults `TARGET_USERMODE` to true when unspecified.

## Control Flow
- The file layers generic NetBSD ELF link/spec behavior under the SH link umbrella by defining the SH subtarget suffix and then reusing `SH_LINK_SPEC`.
- Profiling emits a fixed literal-table sequence containing the local label and `__mcount` symbol.
- Preprocessing and option overrides run through macros rather than runtime code.

## Dependencies
- Depends on generic NetBSD macros such as `NETBSD_LINK_SPEC_ELF`, `NETBSD_CPP_SPEC`, and `NETBSD_OS_CPP_BUILTINS_ELF`.
- Relies on SH option infrastructure for `TARGET_USERMODE` and `OPTION_SET_P`.
- Assumes NetBSD runtime entry symbol `__start` and profiling symbol `__mcount` exist.

## Integration Points
- Builds a NetBSD-specific SH target by stacking on top of the common SH ELF configuration.
- Influences both preprocessing semantics and final link behavior for NetBSD binaries.
- Supplies profiling output compatible with the NetBSD SH runtime environment.

## Risks
- The profiling sequence is handwritten and assumes stable calling and relocation conventions.
- Forcing `__NO_LEADING_UNDERSCORES__` and `__start` reflects NetBSD ABI policy; if the runtime changes, this header must change in lockstep.
- Like other OS headers, most failures surface late at link or runtime rather than compile time.

## Test/Build Signals
- NetBSD cross builds should verify entry-point selection, linker emulation suffix `_nbsd`, and the expected predefined macros.
- Profiling-enabled link and runtime tests should confirm calls reach `__mcount`.
- Usermode-default tests should verify that the option override only applies when the user did not explicitly set it.
