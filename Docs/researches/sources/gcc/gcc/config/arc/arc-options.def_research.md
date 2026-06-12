# Research: sources/gcc/gcc/config/arc/arc-options.def

## Purpose
This `.def` file is the master catalog of ARC hardware-option bits. It defines the bit encodings, GCC mask associations, and multi-valued option encodings that drive architecture validation, CPU defaults, and user-visible feature selection.

## Important APIs/Data Structures
- `ARC_OPT(NAME, CODE, MASK, DOC)` entries define simple feature bits such as code density, div/rem, rf16, atomic, ll64, SIMD, and grouped option masks like `FL_FPUD`.
- `ARC_OPTX(NAME, CODE, VAR, VAL, DOC0, DOC1)` entries define individual values within multi-valued options such as `arc_mpy_option` and `arc_fpu_build`.
- The file encodes grouped masks for multiplier families and FPU families, making it possible to describe both atomic features and valid value sets.

## Control Flow
- Included by `arc-arch.h` to generate the `enum cpu_flags`.
- Consumed indirectly by CPU and architecture tables, which attach these bitmasks to named `-mcpu` and `-march` values.
- Option-processing code elsewhere interprets the masks and writes the corresponding backend option variables.

## Dependencies
- References GCC option masks like `MASK_CODE_DENSITY` and ARC backend variables like `arc_mpy_option` and `arc_fpu_build`.
- Works in tandem with `arc-opts.h`, which defines the concrete FPU bitfield values used by several `ARC_OPTX` entries.

## Integration Points
- This file is the shared vocabulary used by `arc-arches.def`, `arc-cpus.def`, builtin emission, and option validation.
- The `DOC` strings are also part of diagnostics, so the data serves both semantics and user-facing error reporting.

## Risks
- Because both single-bit options and grouped masks live here, accidental overlap or inconsistent grouping can corrupt validation logic subtly.
- Multi-value option encodings must stay synchronized with the backend variables they target; otherwise command-line options may parse but apply the wrong hardware model.
- Diagnostic text is local here, so poor updates can degrade error clarity even when semantics remain correct.

## Test/Build Signals
- Build-time confirmation comes from successful generation of enums/tables and option-parsing code that consumes them.
- Behavioral validation should cover `-mmpy-option=*`, `-mfpu=*`, grouped feature acceptance/rejection, and diagnostics for invalid combinations.
