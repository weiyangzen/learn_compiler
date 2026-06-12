# Research: sources/gcc/gcc/config/arm/aarch-common.cc

## Purpose
`aarch-common.cc` implements shared ARM/AArch64 backend helpers for RTL pattern recognition, scheduler dependency classification, inline-asm flag-output rewriting, and `-mbranch-protection=` string parsing.

## Important APIs/data structures
- Pattern recognizers include `arm_rtx_shift_left_p`, `aarch_rev16_p`, `aarch_rev16_shleft_mask_imm_p`, and `aarch_rev16_shright_mask_imm_p`.
- Memory-model helpers are `aarch_mm_needs_acquire` and `aarch_mm_needs_release`.
- Dependency-analysis helpers include `arm_early_load_addr_dep`, `arm_early_load_addr_dep_ptr`, `arm_no_early_alu_shift_dep`, `arm_no_early_alu_shift_value_dep`, `arm_no_early_mul_dep`, `arm_no_early_store_addr_dep`, `arm_early_store_addr_dep`, `arm_early_store_addr_dep_ptr`, `arm_mac_accumulator_is_result`, `arm_mac_accumulator_is_mul_result`, and `aarch_accumulator_forwarding`.
- Inline-asm handling is implemented by `arm_md_asm_adjust`.
- Branch-protection option parsing is implemented by `next_tok` and `aarch_validate_mbranch_protection`.
- Internal helpers like `arm_find_sub_rtx_with_code`, `arm_find_shift_sub_rtx`, and `arm_get_set_operands` underpin the higher-level dependency predicates.

## Control flow
- Recognition helpers recursively scan RTX trees with `FOR_EACH_SUBRTX_VAR` to find shifts, `SET`s, and specific bit-manipulation shapes.
- Dependency helpers usually normalize producer and consumer instructions to their defining `SET`s, then test register overlap relationships to classify early/late dependencies for the scheduler.
- `arm_md_asm_adjust` rewrites `=@cc...` outputs in inline asm into a real CC register output plus follow-up RTL moves that materialize boolean integer results.
- `aarch_validate_mbranch_protection` tokenizes the option string on `+`, resets state through the first table entry, validates each token against a table of `aarch_branch_protect_type`, applies handler callbacks, and enforces the "alone" rule.

## Dependencies
- Depends on GCC RTL iteration, memmodel helpers, diagnostics, expression building, and target mode metadata.
- Uses shared declarations from `aarch-common.h` and `aarch-common-protos.h`.
- Expects callers to provide branch-protection type tables with handlers and optional subtype arrays.

## Integration points
- Scheduler descriptions for ARM and AArch64 can call these dependency helpers directly rather than duplicating pattern logic.
- The BTI/branch-protection subsystem shares the option parser infrastructure defined here.
- Inline asm lowering for flag outputs on Arm targets depends on `arm_md_asm_adjust` to turn frontend constraints into valid backend RTL.

## Risks
- The dependency helpers are based on structural RTX matching, so they can become stale if canonical RTL forms change.
- `arm_md_asm_adjust` must translate condition-code constraints exactly; mistakes here would silently miscompile inline asm boolean outputs.
- Branch-protection parsing mutates a duplicated input string in place and depends on correct subtype tables; malformed tables could accept or reject options incorrectly.

## Test/build signals
- Build signals include successful use from machine scheduling descriptions and option parsing code.
- Target tests should cover representative dependency predicates, inline asm flag outputs like `=@cceq`, and branch-protection option strings including invalid tokens, empty segments, subtype combinations, and "alone" violations.
