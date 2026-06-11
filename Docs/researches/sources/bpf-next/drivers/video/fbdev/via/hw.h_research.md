# Research: sources/bpf-next/drivers/video/fbdev/via/hw.h

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/hw.h`
Purpose: central hardware contract for the VIA fbdev driver: output-device bitmasks, register-field packing formulas, chipset-specific FIFO defaults, LCD timing/scaling constants, register-layout structs, PCI IDs, and cross-file function prototypes. Important symbols: `VIA_*` device/state/polarity flags, `IGA*_*_FORMULA` macros, per-chip FIFO constants (`CX700_*`, `VX855_*`, etc.), `struct io_register`, grouped register-description structs, and public helpers like `viafb_set_vclock`, `via_set_source`, `via_set_state`, `viafb_load_FIFO_reg`. Dependencies/integration: includes `viamode.h`, `global.h`, `via_modesetting.h`; nearly every implementation file depends on these layout definitions to translate timing/math into indexed register writes. Risks/study notes: heavy macro arithmetic and register-count constants mean off-by-one or wrong-chip selection would silently program wrong bits; comments documenting exact register locations are valuable for tracing how tables in `lcd.c`, `vt1636.c`, and modesetting code map into hardware.
