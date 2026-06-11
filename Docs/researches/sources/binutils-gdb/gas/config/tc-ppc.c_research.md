# Research: sources/binutils-gdb/gas/config/tc-ppc.c

Source group: `group-000194-eafef66d9ad9`
Grouped report: `Docs/researches/groups/group-000194-eafef66d9ad9_research.md`

## `sources/binutils-gdb/gas/config/tc-ppc.c`

Purpose: target backend for GNU `gas` on PowerPC/POWER, covering instruction parsing/encoding, target option handling, relocation generation, pseudo-ops, DWARF/CFI hooks, and object-format-specific behavior for both ELF and XCOFF. This is the main implementation that binds generic assembler infrastructure to PowerPC ISA tables from `opcode/ppc.h`.

Important symbols/configuration:
- Global target state: `target_big_endian`, `set_target_endian`, `ppc_obj64`, `ppc_cpu`, `sticky`, `ppc_abiversion`, `warn_476`, `nop_limit`.
- Bit-splitting helpers for reloc/immediate semantics: `PPC_LO`, `PPC_HI`, `PPC_HA`, `PPC_HIGHER`, `PPC_HIGHERA`, `PPC_HIGHEST`, `PPC_HIGHESTA`, `SEX16`.
- Pseudo-op registry: `md_pseudo_table[]` dispatches `.byte`, `.machine`, `.tc`, ELF-only directives like `.localentry`/`.abiversion`, and many XCOFF directives like `.csect`, `.dwsect`, `.toc`, `.stabx`.
- Register handling: `pre_defined_registers[]`, `reg_name_search`, `md_operand`, `ppc_parse_name`, `ppc_optimize_expr`. The file supports `%reg` syntax, optional symbolic register names, and CR bit expressions like `4*cr5+eq`.
- Opcode infrastructure: `ppc_setup_opcodes`, `insn_validate`, `ppc_hash`, `insn_obstack`. Instruction availability is filtered by `ppc_cpu` and validated against operand metadata from `powerpc_operands` / opcode tables.
- Option parsing and target selection: `md_parse_option`, `ppc_set_cpu`, `ppc_arch`, `ppc_mach`, `ppc_target_format`, `md_show_usage`.
- Assembly path: `md_assemble` parses mnemonic/operands, selects relocations, inserts operands, emits frags, and creates fixups. It also handles VLE, prefixed 8-byte instructions, TLS call syntax, TOC assumptions, and APUinfo side effects.
- Fixup/reloc path: `fixup_size`, `md_apply_fix`, `tc_gen_reloc`, `ppc_force_relocation`, `ppc_fix_adjustable`, `md_pcrel_from_section`. This is where PowerPC-specific relocation semantics, RELA usage, DS/DQ fields, TOC/TLS handling, and localentry branch constraints are enforced.
- Alignment/NOP handling: `ppc_nop_select`, `ppc_handle_align`, `ppc_frag_check` choose VLE vs classic NOPs and special Power6/7 group-terminating NOP encodings.

Dependencies and integration role:
- Includes generic GAS/BFD pieces: `as.h`, `subsegs.h`, `dw2gencfi.h`, and object-format headers under `elf/*` or `coff/*`.
- ISA/ABI data comes from `opcode/ppc.h`, especially opcode tables, operand descriptors, CPU feature flags, and operand insertion callbacks.
- Interacts with generic assembler globals and services such as `input_line_pointer`, `expression()`, `fix_new_exp()`, `frag_more()`, `subseg_set()`, `bfd_set_private_flags()`, `elf_elfheader()`, and symbol-table helpers.
- XCOFF path builds significant format-specific machinery locally: csect/subsegment management, TOC section modeling, debug-section bookkeeping, storage classes, and symbol post-processing.

Risks / tricky areas:
- The file is highly stateful; correctness depends on `ppc_cpu`, endianness, and object format being synchronized across parsing, frag creation, and later fixup application.
- `md_assemble` and `md_apply_fix` encode many special cases; regressions are likely when adding new relocations or operand types because logic is duplicated across parse-time selection, fixup sizing, and apply-time rewriting.
- VLE/prefixed instruction support adds alignment and relocation remapping complexity; prefixed instructions also update labels specially to avoid 64-byte-crossing errors.
- XCOFF code path is large and niche; its symbol/csect rules are easy to break because they depend on ordering within the assembler’s symbol list, not just section membership.
- `ppc_setup_opcodes` aborts on validation failures under checking builds, so opcode-table inconsistencies surface early but can be hard to diagnose.
- Warning behavior like `warn_476` depends on previous instruction tracking (`last_insn`, `last_seg`, `last_subseg`), which is subtle around mixed code/data emission.

Study notes:
- Read this file in layers: options/CPU selection, register parsing, opcode table setup, `md_assemble`, then fixup/reloc handling.
- For ELF, the most important specialization points are `ppc_elf_suffix`, `ppc_elf_parse_cons`, `ppc_elf_validate_fix`, `ppc_frob_file_before_adjust`, and `ppc_elf_md_finish`.
- For XCOFF, focus on `.csect`/`.toc`/`.tc` flow, `ppc_change_csect`, `ppc_frob_symbol`, and `ppc_adjust_symtab`; these define how AIX-style assembly maps onto GAS internals.
- The file doubles as ABI policy: `.localentry`, TOC size warnings, TLS relocation behavior, and DWARF register mapping are all here, not just raw instruction encoding.
