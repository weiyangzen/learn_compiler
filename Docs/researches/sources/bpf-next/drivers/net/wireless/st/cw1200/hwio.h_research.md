# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/hwio.h

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/hwio.h`
- Central register map and low-level API header for CW1200 hardware access.
- Defines bootloader/download layout, silicon ID constants, register IDs, control/config bitfields, and inline wrappers for 16/32-bit register/APB/AHB reads and writes.
- Public APIs are the low-level I/O primitives declared at the bottom (`cw1200_data_*`, `cw1200_reg_*`, `cw1200_indirect_read()`, `cw1200_apb_write()`).
- Integration role: consumed by firmware loading, BH servicing, and transport-neutral register access code.
- Risks/study notes: `cw1200_reg_read_16()` masks with `0xfffff`, which is wider than 16 bits and looks suspicious. This header is the definitive source for queue-mode vs register-mode bit meanings.
