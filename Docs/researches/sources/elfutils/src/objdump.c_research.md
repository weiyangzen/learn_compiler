# Research: sources/elfutils/src/objdump.c

Source group: `group-004719-2ee61976bf7a`
Grouped report: `Docs/researches/groups/group-004719-2ee61976bf7a_research.md`

## `sources/elfutils/src/objdump.c`
- Purpose: lightweight `objdump`-style inspector with three supported modes: relocations, raw section contents, and disassembly.
- Important symbols/configuration: option flags `print_relocs`, `print_full_content`, `print_disasm`; section filter list `section_list`; ELF/archive dispatch in `process_file`/`handle_ar`; mode handlers `show_relocs`, `show_full_content`, `show_disasm`; relocation line formatting in `show_relocs_x`; disassembler callback `disasm_output`.
- Dependencies: `libelf/gelf`, elfutils backend layer `libeblP.h`, `color.h`, and backend disassembly APIs via `DisasmCtx_t`, `disasm_begin`, `disasm_cb`, `disasm_end`.
- Integration role: display-oriented companion to `nm` and `elflint`. It exposes relocation records, section bytes, and instruction decoding using backend-specific disassemblers.
- Risks: parser requires at least one action; if both `-r` and `-d` are set, relocation output is suppressed by `if (print_relocs && !print_disasm)`; content dumping is limited to `SHT_PROGBITS`; disassembly quality is backend-dependent and the format string is explicitly noted as not ideal for all architectures.
- Study notes: `section_match` is the main filter gate used by all output modes. For relocations, symbol resolution supports `SHT_SYMTAB_SHNDX`; for disassembly, the backend API is the real engine and this file is mostly formatting/orchestration.
