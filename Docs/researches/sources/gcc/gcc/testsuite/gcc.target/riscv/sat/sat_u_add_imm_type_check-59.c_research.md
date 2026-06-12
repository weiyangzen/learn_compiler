# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sat/sat_u_add_imm_type_check-59.c

## Purpose
Compile-only type-check regression for saturating add. It expands `DEF_SAT_U_SUB_IMM_TYPE_CHECK_FMT_4(0, uint8_t, -43)`, `DEF_SAT_U_SUB_IMM_TYPE_CHECK_FMT_4(1, uint8_t, 269)`, `DEF_SAT_U_SUB_IMM_TYPE_CHECK_FMT_4(2, uint8_t, 369u)`, and 6 more helper expansion(s) to prove that out-of-range or awkwardly typed immediates do not collapse into the RISC-V saturation idiom.

## Important APIs/Data Structures
- Expands `DEF_SAT_U_SUB_IMM_TYPE_CHECK_FMT_4(0, uint8_t, -43)`.
- Expands `DEF_SAT_U_SUB_IMM_TYPE_CHECK_FMT_4(1, uint8_t, 269)`.
- Expands `DEF_SAT_U_SUB_IMM_TYPE_CHECK_FMT_4(2, uint8_t, 369u)`.
- Expands `DEF_SAT_U_SUB_IMM_TYPE_CHECK_FMT_4(3, uint16_t, -4)`.
- Expands `DEF_SAT_U_SUB_IMM_TYPE_CHECK_FMT_4(4, uint16_t, 65579)`.
- Expands `DEF_SAT_U_SUB_IMM_TYPE_CHECK_FMT_4(5, uint16_t, 65679u)`.
- Expands `... 3 more DEF_* expansion(s)`.

## Control Flow
The file is compile-only. Control flow is limited to the helper emitted by the `DEF_*` macro expansions, while the DejaGNU post-pass scans the optimized dump and assembly output for the expected saturation pattern.

## Dependencies
- Includes "sat_arith.h".
- Relies on the DejaGNU action `compile`.
- Target coverage is constrained to RV64-relevant RISC-V configurations.

## Integration Points
- `sat_arith.h` provides the macro templates that materialize the helper under test.
- The file integrates with GCC testsuite dump scanning, so optimizer canonicalization must still surface the same `.SAT_*` token in the `optimized` dump.

## Risks
- Recognition is brittle against optimizer canonicalization changes: a semantically equivalent rewrite can still fail the dump-pattern assertion.
- Immediate typing is the core risk here: front-end constant folding, sign extension, or width inference changes can flip whether the pattern should combine.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `-march=rv64gc -mabi=lp64d -fdump-tree-optimized`.
- Optimized dump must not contain `.SAT_ADD ` in `optimized`.
