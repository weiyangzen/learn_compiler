# Research: sources/binutils-gdb/gas/config/tc-rx.c

Source group: `group-000196-0cf0767d0c6d`
Grouped report: `Docs/researches/groups/group-000196-0cf0767d0c6d_research.md`

## `sources/binutils-gdb/gas/config/tc-rx.c`
Purpose: GAS backend for Renesas RX, covering parsing of RX and Renesas as100 dialect features, instruction encoding, ELF flags, GP/PID support, relocation generation, and substantial branch/immediate relaxation logic.

Important symbols/configuration:
- Global mode/config state: `target_big_endian`, `elf_flags`, `rx_use_conventional_section_names`, `rx_use_small_data_limit`, `rx_pid_mode`, `rx_num_int_regs`, `rx_cpu`.
- `rx_bytesT` is the instruction staging structure, extended beyond RL78 with `post[]`, special negative `n_base` markers, and fetch-alignment support.
- CLI options control endian, doubles, section naming, small-data, relax, PID, ABI, CPU variant, string-instruction policy.
- As100 compatibility features:
  - `rx_include` implements nonstandard `.INCLUDE` search semantics.
  - `rx_section` / `parse_rx_section` accept Renesas `.SECTION` syntax.
  - `scan_for_infix_rx_pseudo_ops` handles infix `.EQU` etc.
  - `rx_start_line` rewrites `?`, `?+`, `?-` local-label syntax.
- Relaxation/emission helpers: `rx_relax`, `rx_linkrelax_*`, `rx_base*`, `rx_op`, `rx_field`, `rx_disp3`, `rx_field5s*`, `rx_bfield`.
- Relaxation pipeline: `rx_fetchalign`, `rx_frag_init`, `rx_handle_align`, `rx_relax_frag`, `md_convert_frag`.

Dependencies:
- GAS core plus RX-specific reloc/ELF definitions from `elf/rx.h` and `rx-defs.h`.
- External lexer/parser `rx_lex_init()` / `rx_parse()` generate staged instruction data.

Integration role:
- Encodes RX instructions and pseudo-ops, preserves assembler dialect compatibility, initializes ABI helper symbols (`__gp`, `__pid_base`, `__rx_*_defined`), and expands abstract BFD relocs into RX relocation programs in `tc_gen_reloc`.
- Implements both assembler-time and linker-assisted relaxation for branches and variable-width immediates.
- `rx_handle_align` also emits optimized NOP padding in text sections.

Risks:
- Complex relax logic depends on staged metadata conventions; special-case `ri` selection for mixed disp/imm relaxation is easy to break.
- RX has split endianness semantics: instruction fields are always little-endian at opcode level (`RX_OPCODE_BIG_ENDIAN 0`), while data output obeys `target_big_endian`; multiple code paths must keep this distinction straight.
- GP-relative reloc generation lazily creates/finds `__gp`; behavior differs before/after symbol table freeze.
- `rx_include` manually edits input buffers and filesystem paths; path handling and environment lookup (`INC100`) are more exposed than ordinary GAS `.include`.

Study notes:
- The most important subsystems are: as100 compatibility layer, staged encoding in `rx_bytesT`, and `tc_gen_reloc`’s multi-reloc expansions (`RX_DIFF`, `RX_GPREL*`, `RX_NEG32`).
- `rx_fetchalign` is unusual: it creates synthetic machine-dependent frags used only to align following instructions against an 8-byte boundary.
