# Research: sources/gcc/gcc/config/arc/driver-arc.cc

## Purpose
`driver-arc.cc` provides ARC-specific GCC driver glue, translating `-mcpu=` selection into assembler flags that match the selected ARC architecture and optional features.

## Important APIs/data structures
- The file exports `const char *arc_cpu_to_as (int argc, const char **argv)`.
- It uses the ARC CPU table `arc_cpu_types`, the CPU descriptor type `arc_cpu_t`, architecture IDs such as `BASE_ARCH_em`, `BASE_ARCH_hs`, `BASE_ARCH_700`, `BASE_ARCH_6xx`, processor IDs such as `PROCESSOR_nps400`, and feature flags such as `FL_CD`, `FL_FPUDA`, `FL_SPFP`, `FL_DPFP`, `FL_MUL64`, and `FL_MUL32x16`.
- It returns concatenated assembler option strings like `-mcpu=arcem`, `-mspfp`, `-mdpfp`, `-mcode-density`, `-mcpu=archs`, and `-mEA`.

## Control flow
- If no explicit CPU argument is provided, the function picks `TARGET_CPU_DEFAULT` from `arc_cpu_types`.
- Otherwise it scans the CPU table linearly by comparing the requested CPU name with `arc_selected_cpu->name`.
- A `switch` on `arch_info->arch_id` emits different assembler argument bundles per base architecture.
- EM cores accumulate feature-specific flags, HS returns a fixed `-mcpu=archs`, ARC700 adds `-mEA` and recognizes NPS400 specially, and 6xx variants infer multiplication-related assembler flags.
- Unknown architecture IDs end in `gcc_unreachable ()`.

## Dependencies
- Depends on target headers pulled through `tm.h`, where CPU tables and flag constants are declared.
- Uses GCC support utilities such as `concat`, `strcmp`, and `gcc_unreachable`.
- Called from the `%:cpu_to_as(...)` spec function registered in `arc.h`.

## Integration points
- Bridges the GCC driver option space and the ARC assembler option space.
- Ensures the assembler sees implicit capability flags that may not be represented by a single `-mcpu` switch.
- Its return value is injected into `ASM_SPEC`, so any change here affects every ARC assembly invocation.

## Risks
- Linear lookup assumes unique CPU names and a terminating null entry in `arc_cpu_types`.
- The function can return concatenated strings built incrementally with `concat`; if the feature mapping falls out of sync with assembler expectations, the compiler may silently emit unusable assembler flags.
- HS handling is notably coarser than EM handling, so missing HS feature flags would need to be added here if assembler support becomes more granular.

## Test/build signals
- Build success depends on the ARC CPU tables and constants remaining compatible with this translation logic.
- Useful target tests would inspect the effective assembler command line for representative CPUs such as EM, HS, ARC700, NPS400, and ARC600 feature combinations.
