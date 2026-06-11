# Research: sources/bpf-next/include/linux/amba/serial.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/amba/serial.h`
- Purpose: register map, bit definitions, and platform data for AMBA UART variants (`PL010`, `PL011`, ST extensions, ZTE layout).
- Important symbols: large register-offset macro set (`UART01x_*`, `UART011_*`, `ST_UART011_*`, `ZX_UART011_*`); bitfield definitions for status/control/FIFO/DMA; `struct amba_pl010_data` exposes modem-control callback; `struct amba_pl011_data` carries DMA filter params, polling knobs, and init/exit hooks.
- Dependencies/integration: uses `BIT`, `GENMASK`, `FIELD_PREP_CONST`; integrates with serial drivers, DMAEngine, and platform/SoC-specific UART glue.
- Risks/study notes: multiple vendor layouts share names but differ in offsets and bit positions, especially ZTE and ST-specific registers; code consuming this header must select the correct register family or silently touch wrong hardware state.
