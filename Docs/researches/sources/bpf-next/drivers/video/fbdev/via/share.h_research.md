# Research: sources/bpf-next/drivers/video/fbdev/via/share.h

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/share.h`
Purpose: common register/address/bit definitions and small shared structs used across old VIA fbdev code. Important symbols: `BIT0..BIT7`, IGA identifiers, large sets of `SRxx`/`CRxx` register indices, output-interface enums, hardware-layout enums, timing-index constants, LCD mode/display-method constants, `struct crt_mode_table`, `struct io_reg`. Dependencies/integration: foundational header for almost all VIA files; tables in `viamode.c`, register programming in `lcd.c`, and procfs tuning in `viafbdev.c` all rely on these symbolic indices. Risks/study notes: because this header flattens many unrelated hardware namespaces into one place, misusing a register symbol across port types is easy; it is best read alongside call sites that specify `VIASR`, `VIACR`, or `VIAGR`.
