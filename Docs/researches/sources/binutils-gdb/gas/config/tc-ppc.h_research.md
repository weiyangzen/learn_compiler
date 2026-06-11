# Research: sources/binutils-gdb/gas/config/tc-ppc.h

Source group: `group-000194-eafef66d9ad9`
Grouped report: `Docs/researches/groups/group-000194-eafef66d9ad9_research.md`

## `sources/binutils-gdb/gas/config/tc-ppc.h`

Purpose: target configuration header that plugs PowerPC-specific behavior into GAS via macros, type hooks, and function declarations. It defines the contract between generic assembler code and `tc-ppc.c`.

Important symbols/configuration:
- Target identity macros: `TARGET_ARCH`, `TARGET_MACH`, `TARGET_FORMAT`, backed by `ppc_arch()`, `ppc_mach()`, `ppc_target_format()`.
- Endianness/config defaults: `TARGET_BYTES_BIG_ENDIAN`, `PPC_BIG_ENDIAN`, `OBJ_XCOFF` aliasing when `OBJ_COFF` is set.
- Assembler syntax knobs: `LOCAL_LABELS_FB`, `DOLLAR_DOT`, `TC_STRING_ESCAPES`, `DIFF_EXPR_OK`, `WORKING_DOT_WORD`, `tc_symbol_chars`, `tc_comment_chars`.
- Alignment/fixup hooks: `HANDLE_ALIGN`, `NOP_OPCODE`, `md_frag_check`, `TC_FIX_TYPE`, `TC_INIT_FIX_DATA`. Notably, each fixup stores a snapshot of `ppc_cpu` for later use in `md_apply_fix`.
- ELF hooks: section type/flag helpers, constant-expression relocation parsing, fix adjustability, file/symtab finish hooks, object attributes support (`TC_OBJ_ATTR_v1`).
- XCOFF hooks: symbol extension type `struct ppc_tc_sy`, symbol canonicalization/new-hook, section VMA setup, symbol/symtab post-processing, XCOFF constant parsing.
- Relocation control macros: `TC_FORCE_RELOCATION`, `TC_FORCE_RELOCATION_SUB_LOCAL`, XCOFF-only `TC_FORCE_RELOCATION_SUB_SAME`, `UNDEFINED_DIFFERENCE_OK`, `TC_VALIDATE_FIX_SUB`.
- DWARF/CFI integration: `md_reg_eh_frame_to_debug_frame`, `tc_cfi_frame_initial_instructions`, `tc_regname_to_dw2regnum`, `DWARF2_*` constants, `TARGET_USE_CFIPOP`.

Dependencies and integration role:
- Depends directly on `opcode/ppc.h` for `ppc_cpu_t`.
- Declares interfaces implemented in `tc-ppc.c`; generic GAS includes this header to discover target-specific hooks through preprocessor macros rather than vtables.
- Encodes format split between ELF and XCOFF at compile time, so much of the assembler behavior is selected by macros before runtime.

Risks / tricky areas:
- The macro-heavy design makes control flow non-local; understanding when a target hook runs requires knowing generic GAS extension points.
- `TC_INIT_FIX_DATA` is critical: without preserving `ppc_cpu` per fixup, later fixup application would use end-of-file CPU state and mis-encode mixed-`.machine` sources.
- XCOFF symbol copying and relocation macros are subtle; they rely on target-private symbol fields staying coherent across symbol cloning and backend processing.
- `TC_FORCE_RELOCATION_SUB_LOCAL` and related macros hardcode which relocations can safely become PC-relative; adding new reloc kinds requires updating this policy in sync with `md_apply_fix`.

Study notes:
- Treat this file as the map of all integration points; it is the quickest way to see which `tc-ppc.c` functions matter to generic GAS.
- Separate compile-time policy from runtime logic: this header selects hooks/macros, while `tc-ppc.c` provides the actual implementations.
- For XCOFF work, `struct ppc_tc_sy` is the key private symbol payload to track through the source.
