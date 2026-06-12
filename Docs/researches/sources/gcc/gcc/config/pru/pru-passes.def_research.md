# Research: sources/gcc/gcc/config/pru/pru-passes.def

## Purpose
This pass-definition fragment inserts PRU-specific validation passes into GCC’s pass pipeline at fixed points.

## Important APIs/Data Structures
- `INSERT_PASS_AFTER (pass_ipa_auto_profile_offline, 1, pru_tiabi_check)`.
- `INSERT_PASS_AFTER (pass_warn_function_noreturn, 1, pru_minrt_check)`.

## Control Flow
- The TI ABI validation pass is scheduled after `pass_ipa_auto_profile_offline`, making it an IPA-stage validation.
- The minimal-runtime check is scheduled after `pass_warn_function_noreturn`, placing it late enough in GIMPLE processing to inspect function properties relevant to `main`.

## Dependencies
- Depends on pass factory symbols exposed from `pru-passes.cc`.
- Consumed by GCC pass-building machinery for the PRU target.

## Integration Points
- Defines when PRU diagnostics appear relative to generic optimization/analysis passes.
- Ensures the validation logic participates in the normal target pass-registration workflow.

## Risks
- Changing insertion points could weaken diagnostics or make them run before required analyses are available.
- The minrt comment explicitly depends on CFG/nonreturn analysis quality, so pass placement matters.

## Test/Build Signals
- Pass dump ordering and PRU option-driven diagnostics are the direct signals.
- Any failure to register the pass would show up as missing target errors for invalid TI ABI or minrt programs.
