# Research: sources/gcc/gcc/config/rs6000/rs6000-opts.h

## Purpose
`rs6000-opts.h` is the RS/6000 target's option-handling enum header. It centralizes the canonical enum values and small option-related constants that other RS/6000 source files use when parsing `-mcpu`, `-mtune`, ABI, code-model, vector-unit, stack-protector, and scheduling-related settings.

## Important APIs and Data Structures
- `enum processor_type` lists the supported processor/tuning identities. The comment states that its order must match the MD-file CPU attribute, making the ordinal values semantically important.
- `#define PROCESSOR_FUTURE PROCESSOR_POWER11` aliases `-mtune=future` to current Power11 tuning.
- `enum rs6000_dependence_cost` categorizes dependence-cost models such as `no_dep_costly`, `all_deps_costly`, and `store_to_load_dep_costly`.
- `enum rs6000_nop_insertion` selects sched-finish NOP insertion policy, with sentinel-style numbering rooted at `sched_finish_regroup_exact = 1000`.
- `enum group_termination` distinguishes whether an instruction terminates the current or previous dispatch group.
- `enum rs6000_abi` identifies the active ABI among `ABI_AIX`, `ABI_ELFv2`, `ABI_V4`, and `ABI_DARWIN`.
- `enum rs6000_sdata_type` encodes small-data placement models.
- `enum rs6000_traceback_type` controls AIX-style traceback output policy.
- `enum rs6000_cmodel` defines the 64-bit Linux code models `CMODEL_SMALL`, `CMODEL_MEDIUM`, and `CMODEL_LARGE`.
- `enum rs6000_vector` classifies the vector execution unit expected for a machine mode: `VECTOR_ALTIVEC`, `VECTOR_VSX`, or `VECTOR_P8_VECTOR`.
- `enum stack_protector_guard` selects TLS versus global stack-protector canaries.
- `#define RS6000_CPU_OPTION_NATIVE -1` reserves a special non-enum value for `-mcpu=native`.

## Control Flow
- The header itself has no executable control flow; it supplies enum values and macros consumed by option-parsing and code-generation logic elsewhere in the target.
- Several comments expose implicit control relationships:
  - `processor_type` ordering must align with MD scheduling attributes.
  - `PROCESSOR_FUTURE` deliberately forwards to the newest known tuning target rather than creating a new independent processor ID.
  - `rs6000_vector` values must keep `VECTOR_ALTIVEC`, `VECTOR_VSX`, and `VECTOR_P8_VECTOR` contiguous because dependent macros assume that layout.

## Dependencies
- The file depends on consumers in the RS/6000 backend, especially option-override code, scheduler code, ABI-sensitive frame/layout code, traceback emitters, and vector-mode classification logic.
- The processor ordering is coupled to the machine description (`.md`) CPU attribute, so this header and the MD file must evolve together.
- The code-model comment explicitly scopes `rs6000_cmodel` to 64-bit Linux behavior, implying platform-specific consumers elsewhere.

## Integration Points
- `rs6000_abi`, `rs6000_traceback_type`, and `rs6000_cmodel` are direct integration points for files such as `rs6000-logue.cc`, which switches behavior on ABI and traceback configuration.
- `processor_type`, `rs6000_dependence_cost`, `rs6000_nop_insertion`, and `group_termination` integrate with instruction scheduling and pipeline-tuning code.
- `rs6000_vector` integrates with mode-to-unit selection helpers and any macros that classify whether a mode should use Altivec, VSX, or Power8-vector rules.
- `stack_protector_guard` integrates with stack-protector lowering by choosing whether the canary is read from TLS or a global symbol.
- `RS6000_CPU_OPTION_NATIVE` integrates with option parsing by reserving a sentinel distinct from normal processor-table indexes.

## Risks
- Enum ordering is part of the ABI between target subsystems. Reordering `processor_type` or breaking vector-unit contiguity would silently misalign scheduler tables or helper macros.
- `PROCESSOR_FUTURE` is intentionally a moving alias. That keeps behavior current, but it also means tuning semantics for `-mtune=future` change whenever the alias target changes.
- `RS6000_CPU_OPTION_NATIVE` uses an integer sentinel outside the enum domain, so consumers must treat CPU options as `int` rather than blindly casting to `enum processor_type`.
- The header documents several target policies in comments rather than code checks; if downstream code stops honoring those assumptions, failures could be subtle rather than immediate.

## Test and Build Signals
- Build signals are mostly indirect: compile success of option-parsing code and scheduler tables indicates the enums still match consumer expectations.
- Good regression tests would cover `-mcpu`/`-mtune` selection, ABI-dependent code generation, traceback option output, code-model-specific addressing, vector-unit selection, and stack-protector guard source selection.
- Because processor and vector enum ordering matters, mismatches are likely to show up as wrong generated code or wrong tuning decisions rather than parser errors, so target-specific codegen tests are more useful than simple unit coverage.
