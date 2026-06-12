# Research: sources/gcc/gcc/config/rs6000/rs6000-cpus.def

## Purpose
This definition file is the canonical CPU-name to processor/feature-mask map for the RS/6000 backend. It does not contain executable logic by itself; instead it supplies preprocessor-time data that other RS/6000 sources include after defining `RS6000_CPU(NAME, CPU, FLAGS)`. Its job is to encode the default option-mask bundle selected by each `-mcpu=` spelling and to stage ISA-family masks that higher-level code can reuse.

## Important APIs and data structures
The core API is macro-driven:
- ISA family masks such as `ISA_2_1_MASKS`, `ISA_2_6_MASKS_SERVER`, `ISA_3_1_MASKS_SERVER`, `POWER11_MASKS_SERVER`, and `FUTURE_MASKS_SERVER`.
- umbrella masks such as `POWERPC_MASKS`, `OTHER_VSX_VECTOR_MASKS`, `OTHER_ALTIVEC_MASKS`, `OTHER_POWER10_MASKS`, and `POWERPC_7400_MASK`.
- the repeated `RS6000_CPU("name", PROCESSOR_..., flags)` entries that instantiate a backend-owned table when this file is included.

The file is therefore a declarative data source rather than a normal C++ translation unit. The effective data structure is the consumer-defined table of CPU descriptors, with this file acting as its initializer list.

## Control flow
There is no runtime control flow. The file participates in compile-time control flow through inclusion. A consumer defines `RS6000_CPU`, includes this file, and receives one macro expansion per CPU entry in source order.

The top of the file builds ISA generations incrementally. Later CPU entries then compose those staged masks instead of restating every option bit. For example, newer POWER chips inherit prior ISA masks and layer feature bits such as HTM, MMA, PC-relative addressing, or POWER11/future flags.

Conditional preprocessor flow also handles targets that do not define `OPTION_MASK_STRICT_ALIGN`, providing fallback zero masks so the table can be shared across ports with slightly different option sets.

## Dependencies
This file depends on option-mask macros, processor enum names, and ABI feature constants being defined by surrounding RS/6000 backend headers before inclusion. It is tightly coupled to the option namespace in the target option machinery.

It also depends on documentation and option-parsing code outside this file staying synchronized. The in-file comment explicitly requires updates to `invoke.texi` when adding processors or flags.

## Integration points
The main integration point is RS/6000 option handling. Consumers include this file to build the CPU lookup table that interprets user `-mcpu=` selections and seeds default target feature masks and tuning processor identifiers.

Because the table sometimes deliberately omits hardware-supported features when they are known to be unprofitable, scheduler/tuning code and user-visible option documentation both depend on understanding that this file represents GCC policy defaults, not a pure hardware capability database.

## Risks
The primary risk is silent policy drift. Adding or changing option bits here changes default target behavior for every `-mcpu=` spelling that references the affected mask. That can alter code generation broadly without touching executable logic in the including file.

Mask composition is intentionally subtle. Some comments document features that are withheld by default for performance reasons, such as `PCREL_OPT` or selected fusion settings. Refactors that “simplify” mask definitions can easily re-enable intentionally disabled features.

Because the file is reused by macro inclusion, ordering and macro environment matter. A consumer with an unexpected `RS6000_CPU` definition or missing mask macro will fail at compile time in ways that can be hard to attribute back to this data file.

## Test/build signals
The immediate build signal is successful preprocessing/compilation of the RS/6000 option-handling code that includes this file. There is no standalone executable or unit test for it.

Useful validation signals are:
- tests that verify accepted `-mcpu=` spellings and implied feature flags,
- RS/6000 code-generation tests that diff instruction selection across CPU names,
- documentation sync checks for `invoke.texi`,
- performance/regression runs on representative POWER generations when changing shared ISA masks.
