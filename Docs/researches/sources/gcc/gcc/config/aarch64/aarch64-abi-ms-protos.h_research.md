# Research: sources/gcc/gcc/config/aarch64/aarch64-abi-ms-protos.h

**Purpose**  
Declares the Windows/MS-ABI-specific AArch64 helper functions that integrate variadic `va_list` handling and partial-argument accounting into the target backend.

**Important APIs/Data Structures**  
The four exported declarations are `aarch64_ms_variadic_abi_enum_va_list`, `aarch64_ms_variadic_abi_fn_abi_va_list`, `aarch64_ms_variadic_abi_canonical_va_list_type`, and `aarch64_arg_partial_bytes`. Their signatures show integration with GCC `tree`, `cumulative_args_t`, and `function_arg_info`.

**Control Flow**  
As a prototypes header, it has no runtime flow. Its role is to publish the ABI helper surface to other AArch64 target code.

**Dependencies**  
Depends on GCC front-end and backend types such as `tree`, `cumulative_args_t`, and `function_arg_info`, which must already be visible to includers.

**Integration Points**  
Included by the implementation file and any AArch64 code that needs to call these ABI hooks during builtin creation, ABI selection, or argument-lowering logic.

**Risks**  
Prototype drift is the main local risk. Because these functions are ABI-facing, mismatched declarations would break build consistency quickly.

**Test/Build Signals**  
Primary signals are successful compilation of AArch64 MS-ABI code paths and functional tests for variadic argument lowering and `va_list` typing.
