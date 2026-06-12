# Research: sources/gcc/gcc/config/arc/arc-opts.h

## Purpose
This header defines ARC option-related enums and bitfield constants used by command-line parsing and backend feature selection. It is the bridge between declarative CPU/feature tables and concrete internal option values.

## Important APIs/Data Structures
- `enum processor_type` is generated from `arc-cpus.def` and names every accepted CPU along with `PROCESSOR_generic`.
- FPU feature-bit constants such as `FPU_SP`, `FPU_SF`, `FPU_DP`, `FPU_DD`, `FPX_DP`, and `FPX_QK` define the internal representation of floating-point capability sets.
- Composite constants like `FPU_FPUS`, `FPU_FPUDA_ALL`, and `FPU_FPUD_ALL` map user-facing `-mfpu=` values to bitmasks.
- `DEFAULT_arc_fpu_build` and `DEFAULT_arc_mpy_option` provide sentinel defaults used to detect whether the user explicitly set those options.

## Control Flow
- At compile time, the header expands `arc-cpus.def` into the processor enum.
- During option parsing, ARC backend code compares current values against the `DEFAULT_*` sentinels to decide whether CPU defaults should be applied or preserved.
- FPU combination constants are used when decoding grouped option values and when checking feature predicates later in compilation.

## Dependencies
- Depends on `arc-cpus.def` and is referenced by option-processing code, architecture tables, and builtin logic.
- The bit meanings must align with `arc-options.def` entries that write `arc_fpu_build`.

## Integration Points
- Central to `-mcpu` and `-mfpu` decoding.
- Backend predicates and macro emission ultimately rely on these bit encodings to expose consistent floating-point capabilities.

## Risks
- Sentinel defaults are easy to misuse; if backend code treats them as real feature values, CPU defaulting logic breaks.
- Composite FPU masks must match the documented meaning of each `-mfpu=` spelling or the compiler will misrepresent available instructions.
- Enum ordering generated from `arc-cpus.def` must remain compatible with any code that indexes per-CPU tables.

## Test/Build Signals
- Compilation of ARC option-handling code is the structural signal that enum and bitfield definitions remain valid.
- Targeted tests for `-mfpu=` combinations and default-vs-explicit option precedence are the meaningful behavioral checks.
