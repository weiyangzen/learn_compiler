# Research: sources/gcc/gcc/config/rs6000/aix73.h

## Purpose
This header provides the AIX 7.3 RS/6000 target specialization. It is structurally similar to the 7.1 and 7.2 variants but advances the default ISA and processor baseline again and tags the target environment as AIX 7.3.

## Important APIs/Data Structures
- `SUBTARGET_OVERRIDE_OPTIONS` continues to validate `-maix64`, TOC/cmodel combinations, long-double versus soft-float, and GNU Go feature restrictions.
- `TARGET_DEFAULT` uses `ISA_2_7_MASKS_SERVER` as the non-biarch baseline and enables 64-bit defaults when `RS6000_BI_ARCH` is active.
- `PROCESSOR_DEFAULT` and `PROCESSOR_DEFAULT64` move to `PROCESSOR_POWER8`.
- `TARGET_OS_CPP_BUILTINS()` adds `_AIX73`.
- Multilib and driver-spec families remain exported via `SUBTARGET_EXTRA_SPECS`.

## Control Flow
The same two control centers appear here: the option override macro and the driver specs. The override macro repairs or rejects incompatible options, while the spec strings select 32-bit or 64-bit assembler, preprocessor, linker, library, and startup-file fragments based on the command line.

## Dependencies
- The shared AIX/RS6000 machinery from `aix.h`.
- Option state and helper macros such as `OPTION_SET_P`, `SET_CMODEL`, `TARGET_64BIT`, and `rs6000_isa_flags`.
- `rs6000-cpus.def` for CPU name enumeration and driver coordination.

## Integration Points
This file is the top-level AIX 7.3 config fragment consumed by the GCC driver and RS/6000 option-override path. It influences default code-generation ISA, emitted predefined macros, and how the driver expands toolchain specs.

## Risks
- It inherits the large spec surface of the earlier AIX version headers, so drift between versioned files is easy to introduce.
- Moving the default processor to POWER8 changes the default codegen contract for users who rely on implicit tuning.
- The comment about AIX 7.2 kernel support inside the file suggests copy-forward maintenance; stale comments are a signal that semantic drift is possible too.

## Test/Build Signals
Expected signals are `_AIX73` in predefined macros, POWER8-oriented defaults without explicit CPU flags, valid 32/64-bit link lines, and consistent handling of TOC model and long-double option combinations across the test suite.
