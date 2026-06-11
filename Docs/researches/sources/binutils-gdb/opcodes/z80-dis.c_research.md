# Research: sources/binutils-gdb/opcodes/z80-dis.c

Source group: `group-000583-df54940b0232`
Grouped report: `Docs/researches/groups/group-000583-df54940b0232_research.md`

## `sources/binutils-gdb/opcodes/z80-dis.c`
- Purpose: table-driven disassembler for multiple Z80-family variants: Z80, Z180, eZ80 (Z80/ADL), R800, GBZ80, and Z80N.
- Important symbols/configuration: `struct buffer` tracks base address, fetched bytes, machine mask, and current address-width mode; `struct tab_elt` defines opcode match entries as `(val, mask, printer, text, machine-mask)`; machine-set masks like `INSS_EZ80_ADL`, `INSS_GBZ80`, `INSS_Z80N` gate variant-specific decoding; helper printers (`prt_*`, `arit_*`, `jr_cc`, `pref_*`, `suffix`) format immediates, relocs, prefixes, and indexed addressing; `opc_main`, `opc_main_gbz80`, `opc_ed`, and `opc_ind` are the decode tables.
- Dependencies: only visible external dependency is `disassemble_info`; the rest is self-contained table/formatter logic.
- Integration role: provides family-specific pretty-printing on top of a compact decoder DSL. Prefix handlers recurse or table-switch for `CB`, `ED`, `DD`, `FD`, and eZ80 suffix forms, letting one implementation cover many ISA variants.
- Risks: decoding correctness depends heavily on table order because overlapping matches are common; several entries intentionally use `dump` fallbacks and “do not move this line” comments to preserve precedence. Output formatting sometimes reconstructs instructions via `sprintf` redirection in `suffix`, which is clever but brittle. `data[6]` bounds are tight and protected by `fetch_data`, so extending instruction forms would require care.
- Study notes: understand the file as a mini interpreter over `tab_elt`. Start with `print_insn_z80_buf`, then inspect prefix handlers, then the helper printers that consume additional bytes and set `n_used`.
