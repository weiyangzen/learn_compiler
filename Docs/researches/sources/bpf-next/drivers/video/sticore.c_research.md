# Research: sources/bpf-next/drivers/video/sticore.c

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/video/sticore.c`
- Purpose: core HP STI firmware interface for parisc/PCI graphics, covering ROM discovery, font selection, firmware call marshalling, and primitive text/scroll/clear operations.
- Important symbols/config: global ROM registry `sti_roms[]` / `default_sti`; low-level helpers `store_sti_val()`, `sti_call()`; init/query/render primitives `sti_init_graph()`, `sti_inq_conf()`, `sti_putc()`, `sti_clear()`, `sti_bmove()`; boot params `sti=` and `sti_font=`.
- Dependencies: parisc/PDC/STI firmware interfaces, optional PCI and fb font support, ROM parsing structs from `<video/sticore.h>`, cache flush and low-memory allocation constraints.
- Integration role: discovers STI ROMs from parisc buses or PCI option ROMs, builds `sti_struct`, initializes firmware, chooses fonts, and exports `sti_get_rom()` plus rendering helpers to console code.
- Risks: many paths depend on firmware ABI quirks, 32-vs-64-bit call mode, byte-vs-word mode ROM layouts, and low-address memory; unsupported ROM revisions are explicitly rejected; several loops retry while firmware returns `1`.
- Study notes: ROM parsing and `sti_init_glob_cfg()` are the hardest pieces; font handling can replace ROM fonts with kernel fb fonts; PCI ROM is disabled after copying because ROM and card RAM may overlap.
