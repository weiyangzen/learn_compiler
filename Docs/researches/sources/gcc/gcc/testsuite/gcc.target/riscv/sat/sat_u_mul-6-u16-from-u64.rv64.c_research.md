# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sat/sat_u_mul-6-u16-from-u64.rv64.c

## Purpose
Compile-only recognition test for saturating multiply. It instantiates `DEF_SAT_U_MUL_FMT_5_WRAP(NT, WT)` and expects the optimized dump to contain the RISC-V saturation IR pattern rather than a decomposed scalar sequence.

## Important APIs/Data Structures
- Expands `DEF_SAT_U_MUL_FMT_5_WRAP(NT, WT)`.
- Uses `#define NT uint16_t`.
- Uses `#define WT uint64_t`.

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
- This variant is RV64-specific, usually because widened intermediates or ABI details differ from RV32 lowering.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `-march=rv64gc -mabi=lp64d -fdump-tree-optimized`.
- Optimized dump must contain `.SAT_MUL` exactly `1` time(s) in `optimized`.
