# Research: sources/bpf-next/drivers/nvmem/imx-iim.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/imx-iim.c`
Purpose: read-only NVMEM provider for older i.MX IIM eFuse hardware.

Important symbols: `imx_iim_read()` enables the clock, then reads one byte at a time from banked 32-byte regions using `IIM_BANK_BASE(bank) + reg * 4`; `imx_iim_drvdata` variants define total register counts per SoC.

Dependencies/integration: MMIO + clock-backed platform driver with OF match data. Registers a byte-addressable read-only provider named `imx-iim`.

Risks/study notes: per-byte reads access 32-bit spaced registers, so the physical register model is sparse. Clock enable/disable is done per read call, which is simple but can be expensive.
