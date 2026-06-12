# Research: sources/gcc/libffi/src/riscv/ffi.c

## Purpose
This file is the RISC-V libffi backend. It classifies arguments across integer, floating-point, by-reference, and flattened-struct cases; marshals them into a `call_context`; invokes the assembly call bridge; and implements closure trampoline generation plus closure argument reconstruction.

## Important APIs/data structures
- `call_context`: holds outgoing/incoming `fa[8]`, `a[8]`, and frame save slots used by assembly.
- `call_builder`: mutable cursor over integer regs, float regs, stack slots, and temporary struct-copy space.
- Struct helpers:
  - `flatten_struct`
  - `struct_passed_as_elements`
- Atomic marshalling helpers:
  - `marshal_atom`
  - `unmarshal_atom`
  - `marshal`
  - `unmarshal`
  - `passed_by_ref`
- Public backend APIs:
  - `ffi_prep_cif_machdep`
  - `ffi_prep_cif_machdep_var`
  - `ffi_call`
  - `ffi_call_go`
  - `ffi_prep_closure_loc`
  - `ffi_prep_go_closure`
  - `ffi_closure_inner`

## Control flow
The backend first derives ABI properties from the compiler configuration: XLEN width, floating-point ABI width, register counts, and stack alignment. For hard-float ABIs, `struct_passed_as_elements` recognizes the RISC-V rule that structs flattening to one or two fields with at least one FP field can be split across FP and integer registers if enough registers remain.

`marshal_atom` and `unmarshal_atom` are the lowest-level transfer primitives. They extend or reinterpret small integers to ABI word size, use inline asm to preserve float bit patterns when moving through FP registers, and spill to the overflow stack once integer registers are exhausted.

`marshal` applies higher-level ABI policy. Non-variadic float-like values can use FP registers; large aggregates bigger than two pointers are copied into temporary stack storage and passed by reference; overlong integers and generic small structs are packed into one or two word-sized chunks with variadic alignment fixes. `unmarshal` performs the inverse when decoding closure invocations.

`ffi_call_int` allocates one contiguous block containing overflow arguments, optional hidden return storage, struct-copy space, and the trailing `call_context`. It marshals an implicit return pointer for large returns, marshals each argument with a named-versus-variadic distinction based on `cif->riscv_nfixedargs`, and calls `ffi_call_asm`. After the call, it unmarshals the return value, explicitly re-extending small integer returns because the ABI widens them in registers.

`ffi_prep_closure_loc` emits a six-word trampoline: `auipc`, `ld/lw`, `jr`, `nop`, and two literal words containing the helper address. It then records `cif`, callback, and user data and clears the icache. `ffi_closure_inner` is entered from assembly with saved register arrays and the overflow stack pointer; it reconstructs `avalue`, allocates temporary storage for copied arguments, chooses between by-reference and in-register returns, calls the user callback, and marshals non-void by-value returns back into the saved register context.

## Dependencies
- Public headers: `ffi.h`, `ffi_common.h`.
- Standard headers: `stdlib.h`, `stdint.h`.
- Assembly partner: `riscv/sysv.S`.
- Compiler-provided builtins such as `__builtin___clear_cache`.

## Integration points
- Shares `call_context` layout and frame assumptions with `ffi_call_asm`, `ffi_closure_asm`, and `ffi_go_closure_asm`.
- Uses `riscv_nfixedargs` from `ffitarget.h` to enforce variadic register-allocation differences.
- Closure trampolines point directly at `ffi_closure_asm`, while Go closures use a fixed external entry.

## Risks
- The flattened-struct logic is ABI-specific and stateful because it depends on remaining register counts; subtle changes can break mixed FP/integer aggregate passing.
- Small integer return re-extension is easy to miss but required for correct signedness.
- The code uses temporary copies for aggregates and closure argument storage; size/alignment mistakes would corrupt seemingly unrelated arguments.

## Test/build signals
- Distinct paths exist for RV32/RV64 and soft-float/single-float/double-float ABIs.
- The file supports both ordinary and Go closures.
- `FFI_ASSERT` usage and the strict ABI bounds checks in closure preparation provide built-in validation points.
