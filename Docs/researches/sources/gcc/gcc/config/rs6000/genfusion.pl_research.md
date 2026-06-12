# Research: sources/gcc/gcc/config/rs6000/genfusion.pl

## Purpose
This Perl generator emits machine-description fragments for RS/6000 Power10 instruction-fusion patterns. Its output is intended to become a generated `.md` file containing fused load-compare-immediate, logical-plus-arithmetic, and add-add instruction patterns guarded by `TARGET_P10_FUSION`.

## Important APIs/Data Structures
- `mode_to_ldst_char($mode)` maps RTL modes (`DI`, `SI`, `HI`, `QI`) to load/store mnemonic characters.
- `gen_ld_cmpi_p10_one($lmode, $result, $ccmode)` builds one `define_insn_and_split` pattern for fused load plus compare-immediate sequences, including DS-form versus D-form addressing decisions and sign/zero extension handling.
- `gen_ld_cmpi_p10()` enumerates load modes, result modes, and condition-code modes to emit the full family of load/compare fusion patterns.
- `gen_logical_addsubf()` generates `define_insn` patterns that fuse logical operations with later logical/add/subf operations for both scalar GPR and vector VM forms.
- `gen_addadd()` generates scalar and vector add-add fusion patterns.
- Internal lookup tables such as `%logicals`, `%logicals_addsub`, `%complement`, `%invert`, `%commute2`, and `%rtlop` drive mnemonic selection and RTL-expression synthesis.

## Control Flow
The script starts by printing a generated-file prologue, then executes three top-level generators: `gen_ld_cmpi_p10()`, `gen_logical_addsubf()`, and `gen_addadd()`. Each generator expands nested loops over operand modes and operation families, derives constraints and RTL expressions, and prints the corresponding `define_insn` or `define_insn_and_split` blocks. The branching inside `gen_ld_cmpi_p10_one` handles Power10-prefixed-load corner cases such as `lwa`, DS-form address constraints, and whether a separate extension step is needed before comparing.

## Dependencies
- Requires Perl with `strict` and `warnings`.
- Assumes the generated output will be consumed by GCC's machine-description parser and references RS/6000 backend predicates/helpers such as `non_update_memory_operand`, `cc_reg_not_cr0_operand`, and `address_is_non_pfx_d_or_x`.
- Encodes backend-specific mode names, constraint letters, instruction mnemonics, and attributes like `type`, `cost`, `length`, and `sign_extend`.

## Integration Points
- Used during GCC build-time code generation to create RS/6000 fusion pattern definitions rather than being compiled into the compiler itself.
- The emitted patterns integrate with reload-completed splits, instruction scheduling, costing, and fusion-aware code generation in the RS/6000 backend.
- Its output must stay consistent with backend helpers in `rs6000.cc` and with Power10 instruction-format rules.

## Risks
- The script hardcodes nontrivial backend assumptions, especially around prefixed-load detection and the `lwa` DS-form special case called out in comments; backend changes can silently invalidate generated patterns.
- Because it prints raw machine-description text, small string-generation bugs can produce syntactically valid but semantically wrong RTL patterns across a large combinatorial family.
- Constraint and operand-order logic for `subf`, complemented logical forms, and commuting cases is dense and easy to regress without targeted generated-output review.

## Test/Build Signals
- The primary signal is successful regeneration and parsing of the generated machine-description file during GCC build steps.
- RS/6000 codegen tests for `TARGET_P10_FUSION` should show fused load-compare and logical/arithmetic instruction sequences in assembly.
- Backend bootstrap or `gen*` regeneration diffs are useful signals because unexpected churn often indicates a generator logic change.
- Failures in MD parsing, reload splits, or Power10 instruction-selection tests would point directly at this script.
