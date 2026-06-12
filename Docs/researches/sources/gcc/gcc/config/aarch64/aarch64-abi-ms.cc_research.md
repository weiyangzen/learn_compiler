# Research: sources/gcc/gcc/config/aarch64/aarch64-abi-ms.cc

**Purpose**  
Implements Windows-specific AArch64 ABI helpers for variadic `va_list` typing and partial-argument accounting.

**Important APIs/Data Structures**  
`aarch64_ms_variadic_abi_enum_va_list` enumerates the target-specific builtin type `__builtin_ms_va_list`. `aarch64_ms_variadic_abi_fn_abi_va_list` chooses `ms_va_list_type_node` when a function uses `ARM_PCS_MS_VARIADIC`, otherwise falls back to `std_fn_abi_va_list`. `aarch64_ms_variadic_abi_canonical_va_list_type` recognizes the `"ms_abi va_list"` attribute. `aarch64_arg_partial_bytes` computes stack-split argument bytes for MS variadic calls from `CUMULATIVE_ARGS`.

**Control Flow**  
The code is straightforward dispatch logic. Enumeration returns exactly one builtin type at index 0. Function-specific `va_list` selection branches on the function ABI ID. Canonical-type lookup checks attributes. Partial-byte computation returns nonzero only for MS variadic calls whose arguments are split between the last argument registers and the stack.

**Dependencies**  
Depends on GCC target/backend tree infrastructure, builtin type globals like `ms_va_list_type_node`, ABI helpers such as `fndecl_abi`, and AArch64 cumulative-argument layout details.

**Integration Points**  
These functions are used by common builtin creation, function ABI typing, and argument-passing logic in the AArch64 backend when targeting the Microsoft ABI.

**Risks**  
The implementation is small but ABI-sensitive. Any mismatch with the surrounding AArch64 calling-convention code would break variadic interoperability on Windows. The partial-byte logic also assumes `CUMULATIVE_ARGS` fields are already populated according to MS-ABI lowering rules.

**Test/Build Signals**  
Best signals are AArch64 Windows variadic-call ABI tests, builtin `va_list` type checks, and argument-splitting cases where a variadic argument straddles registers and stack.
