# Research: sources/binutils-gdb/opcodes/ppc-dis.c

Source group: `group-000573-83acca48a07f`
Grouped report: `Docs/researches/groups/group-000573-83acca48a07f_research.md`

## `sources/binutils-gdb/opcodes/ppc-dis.c`
Purpose: large hand-written PowerPC/POWER disassembler supporting multiple dialects, endian modes, VLE/LSP/SPE2/prefixed encodings, styled output, and disassembler option parsing.

Important symbols/configuration: `struct dis_private` caches parsed dialect and `.got`/`.plt` section buffers; `ppc_opts[]` maps `-m`/`-M` option strings to `ppc_cpu_t` flag sets and sticky feature bits; `ppc_parse_cpu`, `ppc_parse_option`, and `powerpc_init_dialect` build the active dialect from `info->mach` plus user options. Several lazy-built index arrays (`powerpc_opcd_indices`, `prefix_opcd_indices`, `vle_opcd_indices`, `lsp_opcd_indices`, `spe2_opcd_indices`) accelerate opcode lookup. Decode paths are split across `lookup_powerpc`, `lookup_prefix`, `lookup_vle`, `lookup_lsp`, and `lookup_spe2`. `print_insn_powerpc` reads bytes, selects the correct table, extracts operands, prints styled registers/immediates/addresses, and annotates some PC-relative `pld` references with `.got`/`.plt` symbol info.

Dependencies: BFD/ELF (`elf-bfd.h`, `elf/ppc.h`), `disassemble.h`, i18n via `opintl.h`, opcode tables/operands from `opcode/ppc.h`, and libiberty allocation helpers.

Integration role: this is the central PowerPC disassembly engine used by big-endian and little-endian entry points, with setup/teardown via `disassemble_init_powerpc` and `disassemble_free_powerpc`. It bridges raw instruction tables, ELF section metadata, relocations, and the generic disassembler callback interface.

Risks: static lazy initialization of opcode index arrays and option metadata is not synchronized, so concurrent first-time use would be racy. `disassemble_free_powerpc` frees cached section buffers but does not visibly free the `private_data` struct allocated by `calloc`, suggesting a leak unless external code reclaims it. Decode correctness also depends on nuanced dialect flags and table ordering.

Study notes: this file is both decoder and policy layer. The visible design pattern is: derive dialect, narrow search with precomputed opcode segments, validate operand extractors, then print operands according to per-operand flags. The optional-operand suppression logic and PC-relative annotation path are worth studying if you need to understand PowerPC output differences across modes.
