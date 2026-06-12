# Research: sources/gcc/gcc/config/gcn/gcn-hsa.h

## Purpose
This header defines the ELF/HSA object-format and toolchain-facing assembly policy for the AMD GCN offload target. It customizes assembler directives, common/BSS emission, symbol formatting, LLVM assembler flags, linker defaults, and debug-info policy.

## Important APIs/data structures
- Section and label macros: `TEXT_SECTION_ASM_OP`, `BSS_SECTION_ASM_OP`, `DATA_SECTION_ASM_OP`, `SET_ASM_OP`, `LOCAL_LABEL_PREFIX`, `USER_LABEL_PREFIX`, `GLOBAL_ASM_OP`.
- Assembly emitters: `ASM_OUTPUT_ALIGNED_BSS`, `ASM_DECLARE_FUNCTION_NAME`, `ASM_OUTPUT_ALIGNED_COMMON`, `ASM_OUTPUT_LABEL`, `ASM_WEAKEN_DECL`, `ASM_OUTPUT_LABELREF`, `ASM_OUTPUT_SYMBOL_REF`, `ASM_OUTPUT_ADDR_DIFF_ELT`, `ASM_OUTPUT_ADDR_VEC_ELT`, `ASM_OUTPUT_ALIGN`, `ASM_OUTPUT_ALIGN_WITH_NOP`.
- External helper declarations: `gcn_local_sym_hash`, plus implicit dependence on `gcn_hsa_declare_function_name`, `gcn_asm_weaken_decl`, and `gcn_asm_output_symbol_ref`.
- Toolchain specs: `GOMP_SELF_SPECS`, `ASM_SPEC`, `LINK_SPEC`, `LIB_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`.
- Debug/unwind policy: `PREFERRED_DEBUGGING_TYPE`, `DWARF2_DEBUGGING_INFO`, `DWARF2_ASM_LINE_DEBUG_INFO`, `EH_FRAME_THROUGH_COLLECT2`, `DEBUGGER_REGNO`.

## Control flow
This file is declarative. GCC uses it during final emission:
- Named-section, BSS/common, and function declaration macros steer assembly syntax toward LLVM’s AMDGCN assembler.
- `ASM_SPEC` constructs the `llvm-mc` style invocation, including target triple, `-mcpu`, ABI version, and hsaco attribute options from included device macros.
- Link specs then force `--pie --export-dynamic` and use `crt0.o` to provide `_start`.
- Debugger register queries dispatch through `gcn_dwarf_register_number`.

## Dependencies
- Requires ELF object-format support (`OBJECT_FORMAT_ELF`) and errors out if included too early.
- Depends on GCN backend helper functions declared elsewhere and on generated device-option macros from `gcn-device-macros.h`.
- Assumes LLVM assembler/linker semantics, including log2-based common alignment and AMDGCN-specific fill values for nop alignment.

## Integration points
- Included by the GCN target configuration to override generic ELF behavior.
- Ties GCC’s final assembly emitter to LLVM-based offload tools rather than GNU as conventions.
- Works with device metadata and debug hooks defined elsewhere in the GCN backend.

## Risks
- This header bridges GCC to a non-GNU assembler; syntax mismatches here become assembler failures immediately.
- `EH_FRAME_THROUGH_COLLECT2` is explicitly marked as questionable in the comment, so unwind/debug behavior is known to be provisional.
- The `GOMP_SELF_SPECS` override suppresses default `-pthread`; if the broader driver logic changes, GCN offload builds could pick up unsupported host flags.

## Test/build signals
- Successful offload assembly and linking through LLVM tools are the key signals.
- Debug-info validation should check register-number mappings and line tables.
- Failures here would usually appear as assembler syntax errors, linker-option errors, or malformed code objects rather than C++ compile errors.
