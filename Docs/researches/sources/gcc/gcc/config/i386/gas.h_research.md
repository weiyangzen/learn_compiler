# Research: sources/gcc/gcc/config/i386/gas.h

## Purpose
This header customizes GCC's assembler-output behavior when targeting GNU assembler on i386. It adjusts syntax expectations, alignment directives, opcode spelling, comment syntax, and file-start behavior.

## Important APIs/data structures
- `TARGET_ASM_OUTPUT_IDENT`
- `ASM_OUTPUT_ALIGN`
- `ASM_OUTPUT_OPCODE`
- `SHIFT_DOUBLE_OMITS_COUNT`
- `ASM_COMMENT_START`
- `TARGET_ASM_FILE_START_FILE_DIRECTIVE`

## Control flow
This file operates entirely through preprocessor macro overrides:
1. Selects `.ident` emission through `default_asm_output_ident_directive`.
2. If GAS supports `.balign`/`.p2align`, overrides `ASM_OUTPUT_ALIGN` to emit `.balign`.
3. Replaces `ASM_OUTPUT_OPCODE` so legacy `repz`/`repnz` spellings are rewritten to `repe`/`repne`; otherwise AVX prefix handling is delegated to `ASM_OUTPUT_AVX_PREFIX`.
4. Forces `%cl` to be emitted for shift-double instructions.
5. Uses `#` comments and requires `.file` at assembly start.

## Dependencies
- Depends on GCC's assembler-emission infrastructure and helper macros such as `ASM_OUTPUT_AVX_PREFIX`.
- Conditional behavior depends on `HAVE_GAS_BALIGN_AND_P2ALIGN`.

## Integration points
- Consumed by final assembly emission on GAS-based x86 targets.
- Bridges historical differences between AT&T syntax expectations and what GAS actually accepts.

## Risks
- Opcode-rewrite macros are easy to get subtly wrong because they mutate a pointer into the opcode string.
- Alignment pseudo-op selection affects object layout and debug/exception metadata placement.
- This file intentionally diverges from other assembler configurations, so cross-target assumptions can break here.

## Test/build signals
- Strong signals are assembler output tests that inspect emitted `.balign`, comment style, and rewritten `repe`/`repne` opcodes.
- End-to-end builds on GAS targets catch syntax regressions quickly.
