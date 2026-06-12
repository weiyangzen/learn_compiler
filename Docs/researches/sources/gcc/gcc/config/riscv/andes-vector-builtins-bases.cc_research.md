# Research: sources/gcc/gcc/config/riscv/andes-vector-builtins-bases.cc

## Purpose
Implements Andes custom RVV intrinsic behavior by defining `function_base` subclasses that expand Andes vector builtins into exact RISC-V vector instruction patterns.

## Important APIs/data structures
- `nds_vfncvtbf16_f`, `nds_vfwcvtbf16_f`, `nds_nibbleload`, `nds_vfpmad`, `nds_vd4dot`, and `nds_vd4dotsu`: `function_base` subclasses.
- Static singleton objects such as `nds_vfwcvt_s_obj` and `nds_vfpmadt_obj`.
- `BASE(NAME)` macro that exposes each singleton through `namespace bases`.

## Control flow
Each builtin class overrides small policy methods such as mask handling or FRM usage, then implements `expand(function_expander&)` to choose the correct generated insn (`code_for_pred_*`). Registration is static: singleton objects are created once and published as `const function_base *` handles.

## Dependencies
Depends on GCC vector builtin infrastructure from `riscv-vector-builtins.h`, shapes, and base classes, plus generated insn-code helpers like `code_for_pred_nds_vfncvt_bf16`, `code_for_pred_intload_mov`, and `code_for_pred_nds_vd4dot`.

## Integration points
These base objects are referenced by the Andes RVV builtin registry declared in the paired header and function definition tables. They sit underneath the generic RISC-V vector builtin pipeline rather than the scalar builtin path in `riscv-builtins.cc`.

## Risks
The implementation is thin but tightly coupled to generated pattern names and vector mode expectations. Any change in predicate policy, FRM handling, or widen/contiguous-load expansion contracts can silently miscompile custom intrinsics.

## Test/build signals
No self-test is embedded. Build failures typically come from missing generated insn helpers or interface drift with `function_base`. Functional validation requires compiling Andes RVV intrinsics and checking emitted RTL/asm for the intended instructions.
