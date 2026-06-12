# Research: sources/gcc/gcc/config/riscv/genrvv-type-indexer.cc

## Purpose
Builds the generated RVV type-index table that maps each vector type to related mask, signed/unsigned, EEW reinterpretation, truncation, LMUL, tuple, and BF16/float companion types.

## Important APIs/data structures
- Validation helpers `valid_type(...)`.
- Name constructors such as `to_lmul`, `inttype`, `floattype`, `bfloat16_type`, `maskmode`, and `same_ratio_eew_type`.
- `main(int argc, const char **argv)` which emits many `DEF_RVV_TYPE_INDEX` records.

## Control flow
After opening the output file named by `argv[1]`, `main` prints a generated-file banner and then emits table rows in phases: pure mask types, integer vector types, BF16 vectors, and floating vectors. Each phase iterates over SEW/LMUL/NF combinations, skips invalid encodings with `valid_type`, and fills a dense table of related type names or `INVALID` placeholders.

## Dependencies
Uses only low-level runtime headers plus GCC support headers for build integration. The output format assumes a consumer that understands `DEF_RVV_TYPE_INDEX` and the exact field order emitted here.

## Integration points
This is a build-time generator supporting the RISC-V vector intrinsic/type system. Downstream RVV builtin code uses the generated table to reason about compatible and transformed vector types.

## Risks
The emitted table is large and formula-driven, so an arithmetic bug can corrupt many derived type relationships at once. The generator also bakes in current RVV naming conventions and BF16 assumptions.

## Test/build signals
There are no self-tests in the file. Confidence comes from successful generator execution and RVV intrinsic/type tests that exercise reinterpretation, widening/narrowing, tuple, and BF16 cases.
