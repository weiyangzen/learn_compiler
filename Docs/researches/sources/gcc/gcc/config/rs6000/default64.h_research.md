# Research: sources/gcc/gcc/config/rs6000/default64.h

## Purpose
This header selects default 64-bit Linux RS/6000 code-generation settings, with different defaults for little-endian and big-endian builds.

## Important APIs/Data Structures
- It temporarily includes `rs6000-cpus.def` via a no-op `RS6000_CPU` macro to keep CPU definitions in scope consistently with other target fragments.
- `TARGET_DEFAULT` is redefined based on whether `MASK_LITTLE_ENDIAN` is present in the existing default mask.
- On little-endian configurations, the default becomes `ISA_2_7_MASKS_SERVER | MASK_POWERPC64 | MASK_64BIT | MASK_LITTLE_ENDIAN`.
- On big-endian configurations, the default becomes a Power4-era 64-bit baseline with several optimization flags.
- `ASM_DEFAULT_SPEC` is set to `-mpower8` for little-endian and `-mpower4` for big-endian.

## Control Flow
All control flow is compile-time, using `#if (TARGET_DEFAULT & MASK_LITTLE_ENDIAN)` to pick one default target profile. The chosen branch sets both the machine mask and the assembler default.

## Dependencies
- Prior definition of `TARGET_DEFAULT`.
- RS/6000 mask constants such as `ISA_2_7_MASKS_SERVER`, `MASK_POWERPC64`, and `MASK_LITTLE_ENDIAN`.
- `rs6000-cpus.def`, though this file does not consume its contents directly beyond inclusion consistency.

## Integration Points
This fragment is used by Linux RS/6000 configurations that want to default to 64-bit mode. It primarily influences implicit `-m64` behavior and the assembler ISA level used when the user does not choose one explicitly.

## Risks
- Because it rewrites defaults based on preexisting mask bits, inclusion order matters.
- The big-endian and little-endian branches target very different ISA baselines; accidental reuse in the wrong configuration would materially change generated code.

## Test/Build Signals
Signals include correct implicit 64-bit defaults, correct `-mpower8` versus `-mpower4` assembler defaults based on endianness, and stable output when users omit explicit CPU/ABI flags.
