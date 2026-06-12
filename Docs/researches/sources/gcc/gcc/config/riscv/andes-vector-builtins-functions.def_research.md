# Research: sources/gcc/gcc/config/riscv/andes-vector-builtins-functions.def

## Purpose
Provides the Andes RVV intrinsic registry as a macro expansion table, grouping builtin names by required extension and describing their shape, predication set, and operand signature metadata.

## Important APIs/data structures
- `DEF_RVV_FUNCTION(NAME, SHAPE, PREDS, OPS_INFO)` entries.
- `REQUIRED_EXTENSIONS` staging macro.
- Builtin families for `XANDESVBFHCVT`, `XANDESVSINTLOAD`, `XANDESVPACKFPH`, and `XANDESVDOT`.

## Control flow
There is no direct execution path. Callers define `DEF_RVV_FUNCTION`, include this file, and receive one expansion per Andes intrinsic. The file resets `REQUIRED_EXTENSIONS` between extension groups so consumers can attach availability constraints.

## Dependencies
Relies on the surrounding vector builtin generator/registration code to define `DEF_RVV_FUNCTION`, interpret `SHAPE`/`PREDS`/`OPS_INFO`, and understand extension symbols like `XANDESVDOT_EXT`.

## Integration points
Acts as the data bridge between public intrinsic names and the `function_base` implementations in `andes-vector-builtins-bases.cc`, using the generic RISC-V vector builtin machinery.

## Risks
As a pure table, risk comes from incorrect metadata rather than control-flow bugs. Wrong shape or operand descriptors can cause subtle overload resolution or codegen errors while still compiling cleanly.

## Test/build signals
Build problems show up when including code no longer recognizes an extension symbol or operand descriptor. Behavioral confidence requires intrinsic compile tests for each table row.
