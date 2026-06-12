# Research: sources/gcc/gcc/config/riscv/riscv-builtins.cc

## Purpose
Implements the scalar RISC-V builtin registry and expansion path, plus shared builtin type initialization and dispatch into the separate RVV builtin subsystem.

## Important APIs/data structures
- `enum riscv_function_type` generated from `riscv-ftypes.def`.
- `struct riscv_builtin_description` and arrays `riscv_builtins`, `riscv_builtin_decls`, and `riscv_builtin_decl_index`.
- Availability predicates built with `AVAIL(...)`.
- Core entry points `riscv_init_builtins`, `riscv_builtin_decl`, `riscv_expand_builtin`, and `riscv_gimple_fold_builtin`.

## Control flow
Startup builds builtin type nodes (`_Float16`, `__bf16`), initializes RVV builtins, then iterates over `riscv_builtins` to register only currently available scalar builtins. During compilation, `riscv_builtin_decl` maps GCC internal codes back to declarations, `riscv_expand_builtin` dispatches either to RVV expansion or direct scalar insn expansion, and `riscv_gimple_fold_builtin` delegates vector folding opportunities into the RVV subsystem.

## Dependencies
Relies on many GCC front-end/backend internals plus table files such as `riscv-ftypes.def`, `riscv-cmo.def`, `riscv-scalar-crypto.def`, `corev.def`, and `andes.def`. Direct expansion assumes generated insn codes and operand counts remain aligned with builtin descriptors.

## Integration points
This is the scalar builtin hub for the RISC-V port. Vendor tables like CORE-V and Andes plug in here, while vector builtins are attached through the `RISCV_BUILTIN_VECTOR` class and the `riscv_vector` namespace.

## Risks
Descriptor-driven systems fail badly when tables drift: wrong prototypes, stale insn codes, or availability predicates can misdeclare or misexpand builtins. The file also mixes scalar and vector dispatch, so interface drift in the RVV subsystem can surface here.

## Test/build signals
The strongest signals are builtin declaration and expansion tests across standard, crypto, CORE-V, Andes, and vector classes. Build failures often show up as missing insn codes, bad operand counts, or duplicate builtin registration.
