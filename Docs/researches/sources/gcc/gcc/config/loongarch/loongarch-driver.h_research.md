# Research: sources/gcc/gcc/config/loongarch/loongarch-driver.h

## Purpose
This header defines the GCC driver spec wiring for LoongArch. It connects LoongArch helper functions into the spec engine, sets target-specific defaults for preprocessing/cc1/assembler specs, and defines the self-spec sequence that normalizes machine options before later driver phases run.

## Important APIs/data structures
- Optional subtarget override macros:
  - `SUBTARGET_CPP_SPEC`
  - `SUBTARGET_CC1_SPEC`
  - `SUBTARGET_ASM_SPEC`
- Spec bundles:
  - `EXTRA_SPECS`
  - `EXTRA_SPEC_FUNCTIONS`
  - `DRIVER_HANDLE_MACHINE_OPTIONS`
  - `DRIVER_SELF_SPECS`
- Assembler option macros:
  - `ASM_MRELAX_DEFAULT`
  - `ASM_MRELAX_SPEC`
  - `ASM_SPEC`
- ABI-selection spec snippets:
  - `ABI_GRLEN_SPEC`
  - `ABI_SPEC`
- Function declarations for the spec callbacks implemented in `loongarch-driver.cc`.

## Control flow
The header encodes compile-time driver control flow as spec strings. `DRIVER_HANDLE_MACHINE_OPTIONS` runs early self specs, multilib specs, `driver_init`, optional `set_no_link`, one `set_m_parm` call for each supported `-m...=` category, and finally `get_normalized_m_opts`. `ASM_SPEC` conditionally forwards relaxation-related flags to the assembler based on `HAVE_AS_MRELAX_OPTION` and `HAVE_AS_COND_BRANCH_RELAXATION`. `CC1_SPEC` also inserts Ada-specific handling around `-mabi=*`.

## Dependencies
- String constants from `loongarch-str.h`.
- Multilib self-specs from `loongarch-multilib.h`.
- Driver callback implementations in `loongarch-driver.cc`.
- GCC’s generic driver/spec infrastructure.

## Integration points
- Central glue layer between LoongArch option logic and GCC’s generic spec interpreter.
- Allows subtargets to inject extra CPP/CC1/ASM specs while preserving the LoongArch normalization pipeline.
- Couples multilib resolution and machine-option normalization by embedding `MLIB_SELF_SPECS` into the early driver spec flow.

## Risks
- Spec strings are brittle: ordering changes can alter semantics, especially because initialization, deferred parsing, multilib handling, and normalization depend on each other.
- Assembler relaxation behavior is conditioned on build-time feature macros. Misdetected assembler capability would affect emitted flags globally.
- The header includes multiple macro redefinitions (`CPP_SPEC`, `CC1_SPEC`, `ASM_SPEC`), so include-order assumptions in surrounding configuration files matter.

## Test/build signals
- Driver and multilib tests validate that these spec strings invoke the right helper callbacks and pass normalized options downstream.
- Successful target builds with different assembler capability configurations indirectly test the `ASM_MRELAX_*` branches.
