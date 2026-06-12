# Research: sources/gcc/gcc/config/aarch64/aarch64-abi-ms.h

**Purpose**  
Defines compile-time target macros that adapt the AArch64 backend to Windows/MS ABI conventions.

**Important APIs/Data Structures**  
The header fixes register-policy and assembly-behavior macros: `FIXED_X18`, `CALL_USED_X18`, `STATIC_CHAIN_REGNUM`, `ASM_COMMENT_START`, `ASM_OUTPUT_TYPE_DIRECTIVE`, `ASM_DECLARE_FUNCTION_SIZE`, and `TARGET_LONG_DOUBLE_128`. Together they reserve `x18`, select `r17` for static chains, suppress unsupported COFF type directives, emit a comment placeholder for `seh_endproc`, and force 64-bit `long double`.

**Control Flow**  
No runtime control flow exists. The header changes compile-time backend behavior through macro redefinition.

**Dependencies**  
Depends on surrounding AArch64 target headers defining register numbers and assembler helper macros.

**Integration Points**  
Included by AArch64 target configuration for Windows/COFF builds so code generation, asm emission, and ABI sizing rules match platform expectations.

**Risks**  
The file encodes temporary toolchain workarounds, notably lack of binutils support for type directives and SEH end markers. These can become stale once external tool support improves.

**Test/Build Signals**  
Signals include successful AArch64 Windows assembly emission, correct reservation of `x18`, `long double` ABI-size tests, and inspection of generated asm for the intended SEH comment placeholder.
