# Research: sources/gcc/gcc/config/arm/aarch-common-protos.h

## Purpose
`aarch-common-protos.h` is the shared declaration surface between the ARM and AArch64 backends. It advertises helper functions, cost-model structures, asm-adjust hooks, and branch-protection parser types used by both families.

## Important APIs/data structures
- Declares scheduling/dependency helpers such as `aarch_accumulator_forwarding`, `arm_early_load_addr_dep`, `arm_no_early_mul_dep`, and `arm_mac_accumulator_is_result`.
- Declares recognition helpers such as `aarch_rev16_p`, `aarch_mm_needs_acquire`, and `aarch_mm_needs_release`.
- Declares BTI/PAC helpers used by the BTI insertion pass: `aarch_bti_arch_check`, `aarch_bti_enabled`, `aarch_bti_j_insn_p`, `aarch_pac_insn_p`, `aarch_gen_bti_c`, `aarch_gen_bti_j`, and `aarch_fun_is_indirect_return`.
- Defines shared cost-table structures: `alu_cost_table`, `mult_cost_table`, `mem_cost_table`, `fp_cost_table`, `vector_cost_table`, and the aggregate `cpu_cost_table`.
- Declares the inline-asm output adjustment hook `arm_md_asm_adjust`.
- Defines `struct aarch_branch_protect_type`, the table-driven description used to parse `-mbranch-protection=` strings.
- Declares `aarch_validate_mbranch_protection`.

## Control flow
- This file itself contains no executable flow, but it shapes flow elsewhere by defining the shared interfaces that parsing, scheduling, cost modeling, and late RTL hardening code call into.
- The branch-protection parsing structs are particularly important because they enable recursive subtype parsing without hard-coding every string in one parser.

## Dependencies
- Includes `hard-reg-set.h` because `arm_md_asm_adjust` uses `HARD_REG_SET`.
- Assumes GCC core types like `rtx`, `rtx_insn`, `machine_mode`, `vec<>`, `location_t`, and `tree` are available from surrounding includes.

## Integration points
- Used by both ARM and AArch64 target sources as the stable cross-target prototype header.
- Couples `aarch-common.cc`, `aarch-bti-insert.cc`, cost-table headers, and target option parsing code.
- The cost-table structures are instantiated in `aarch-cost-tables.h` and then consumed by per-CPU tuning logic elsewhere.

## Risks
- Prototype drift is the main risk: if an implementation changes signature and this header is not updated, build failures or ODR-style mismatches follow quickly.
- Because the file spans both ARM and AArch64 concerns, accidental target-specific assumptions can leak into the shared interface.

## Test/build signals
- The main signal is successful compilation of both ARM and AArch64 backends against this common header.
- Any break in cost-model structure layout or helper declarations would surface immediately as compile errors in dependent source files.
