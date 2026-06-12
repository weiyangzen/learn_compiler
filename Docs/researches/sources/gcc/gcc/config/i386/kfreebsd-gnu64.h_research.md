# Research: sources/gcc/gcc/config/i386/kfreebsd-gnu64.h

## Purpose
This header provides the GNU/kFreeBSD multilib constants for x86-64 targets. It maps the 32-bit, 64-bit, and x32 modes to their linker emulations and dynamic loader paths.

## Important APIs/Data Structures
Key macros are `GNU_USER_LINK_EMULATION32`, `GNU_USER_LINK_EMULATION64`, `GNU_USER_LINK_EMULATIONX32`, `GLIBC_DYNAMIC_LINKER32`, `GLIBC_DYNAMIC_LINKER64`, and `GLIBC_DYNAMIC_LINKERX32`. Together they define the per-ABI driver parameters for the kFreeBSD family.

## Control Flow
There is no local runtime logic. Higher-level driver-spec code selects one of these constants based on active ABI options such as `-m32`, `-m64`, or x32.

## Dependencies
It depends on the shared x86 GNU-user multilib framework that consumes `*32`, `*64`, and `*X32` macro families. The surrounding target configuration provides the control logic.

## Integration Points
This file plugs into the x86-64 GNU-user target stack and complements headers like `linux64.h` by supplying kFreeBSD-specific values. It is a pure configuration layer rather than a self-contained policy engine.

## Risks
Cross-ABI mismatches are the main risk here: if one loader path or emulation string is wrong, only a subset of multilib builds may fail, which can hide the problem. x32 values are especially easy to neglect because they are less commonly exercised.

## Test/Build Signals
Coverage comes from multilib build tests that inspect 32-bit, 64-bit, and x32 link commands. Runtime smoke tests for startup on each ABI variant are the strongest validation.
