## `sources/binutils-gdb/gas/config/tc-i386.h`
Purpose: target-description header for GAS x86 backends. It wires generic assembler hooks to i386/x86-64-specific parsing, relocation, alignment, fragment handling, DWARF/CFI, and object-format behavior. This file is mostly compile-time policy and ABI glue rather than executable logic.

Important symbols/configuration:
- Target/object format selection is controlled by preprocessor environment such as `OBJ_ELF`, `OBJ_AOUT`, `OBJ_MACH_O`, `TE_PE`, `TE_SOLARIS`, `TE_FreeBSD`, with defaults like `ELF_TARGET_FORMAT`, `ELF_TARGET_FORMAT64`, `AOUT_TARGET_FORMAT`, and `TARGET_FORMAT`.
- Architecture identity comes from `TARGET_ARCH`/`TARGET_MACH` via `i386_arch()` and `i386_mach()`.
- Parser/assembler hooks are bound through macros: `TC_PARSE_CONS_EXPRESSION`, `TC_CONS_FIX_NEW`, `TC_VALIDATE_FIX`, `md_parse_name`, `md_operator`, `md_do_align`, `md_cons_align`, `md_frag_max_var`, `md_generic_table_relax_frag`, `md_generate_nops`, `md_start_line_hook`, `tc_unrecognized_line`.
- CPU/mode modeling is centralized in `enum processor_type` and `enum i386_flag_code` (`CODE_16BIT`, `CODE_32BIT`, `CODE_64BIT`).
- Per-section and per-fragment state lives in `struct i386_segment_info` and `struct i386_tc_frag_data`; the latter tracks ISA/tuning, code mode, NOP/alignment state, branch classification, and promotion restrictions.
- Relocation policy is encoded in `TC_FORCE_RELOCATION_LOCAL`, `TC_FORCE_RELOCATION_ABS`, `EXTERN_FORCE_RELOC`, and format-specific `TC_FORCE_RELOCATION*` Mach-O hooks.
- DWARF/SFrame/SCFI integration is enabled through `TARGET_USE_CFIPOP`, `TARGET_USE_GINSN`, `TARGET_USE_SCFI`, `DWARF2_*` macros, `SCFI_*` constants, and `support_sframe_p`/`SFRAME_*` bindings.

Dependencies:
- Includes `opcodes/i386-opc.h`; relies heavily on GAS core types/macros like `fragS`, `expressionS`, `segT`, `subsegT`, `symbolS`, `operatorT`, `bfd_reloc_code_real_type`, `bfd_vma`, and relocation enums such as `BFD_RELOC_X86_64_GOTPCRELX`.
- Assumes support from BFD/object-format layers and tc-i386.c implementations for all declared externs.
- Object-format behavior varies materially with ELF/PE/Mach-O/AOUT conditionals.

Integration role:
- Acts as the contract between generic GAS infrastructure and the x86 backend implementation.
- Encodes backend-specific behavior without forcing generic code to know x86 details: immediate syntax, local labels, fixup validation, fragment relaxation, code alignment/NOP generation, section typing, and unwind metadata emission.
- The fragment metadata and alignment helpers are especially important for late-stage code-size relaxation and architecture-tuned NOP padding.

Risks:
- Heavy conditional compilation means behavior changes substantially by build target; testing one object format does not validate others.
- Relocation-forcing macros enumerate many x86 relocation kinds explicitly; missing new relocation types could cause incorrect static resolution vs runtime relocation handling.
- `struct i386_tc_frag_data` packs multiple bitfields and mode/tuning knobs; incorrect initialization or stale propagation can silently affect branch relaxation or NOP emission.
- `max_mem_for_rs_align_code()` uses shift arithmetic on `p2align`; callers must keep values sane to avoid edge-case size calculations.
- DWARF/SCFI/SFrame constants assume ABI-specific register numbering and stack rules; backend drift here would corrupt unwind/debug metadata.

Study notes:
- Read this as a hook map first: every `#define md_*`/`TC_*` points to x86-specific behavior implemented elsewhere.
- Focus on three clusters for follow-up: relocation policy, fragment/alignment machinery, and unwind metadata support.
- `HANDLE_ALIGN`, `TC_FRAG_TYPE`, and `md_do_align` are central for understanding how x86 optimized multi-byte NOP padding is deferred and later materialized.
- The file spans both 32-bit i386 and 64-bit x86-64; `PROCESSOR_*`, `CODE_*`, and format macros show where the backend unifies or splits behavior.
