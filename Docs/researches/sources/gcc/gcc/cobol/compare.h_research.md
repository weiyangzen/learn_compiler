# Research: sources/gcc/gcc/cobol/compare.h

## Purpose
`compare.h` is the narrow public interface for the COBOL comparison-lowering logic. It exposes the one entry point other frontend code needs in order to build relational comparisons.

## Important APIs/Data Structures
- `void cobol_compare_relop(tree &left, tree &right, const cbl_refer_t &left_side, const cbl_refer_t &right_side);`

## Control Flow
The header contains no runtime control flow. Callers pass two COBOL references in, and the implementation in `compare.cc` returns tree expressions in `left` and `right` that are ready to feed into GCC relational tree codes such as `EQ_EXPR` or `LT_EXPR`.

## Dependencies
The declaration assumes GCC `tree` and frontend `cbl_refer_t` types are already visible to the includer. It is therefore a thin API layer rather than a self-contained header.

## Integration Points
Any parser or semantic routine that needs a COBOL comparison result can depend on this header without pulling in the large implementation file. It is the seam between COBOL semantic analysis and the detailed comparison-lowering engine.

## Risks
Because the API is intentionally narrow, almost all semantic complexity is hidden in `compare.cc`. The main risk here is interface drift: if operand conventions or result expectations change, the header alone gives little guidance and callers can silently rely on outdated assumptions.

## Test/Build Signals
Build success is the primary signal. Runtime correctness depends entirely on the implementation, but mismatched includes or missing type declarations will surface quickly when translation units include this header.
