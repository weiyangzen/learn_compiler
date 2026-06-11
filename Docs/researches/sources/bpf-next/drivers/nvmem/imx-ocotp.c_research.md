# Research: sources/bpf-next/drivers/nvmem/imx-ocotp.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/imx-ocotp.c`
Purpose: full-featured i.MX6/i.MX7/i.MX8M OCOTP provider with read and fuse-program support.

Important symbols: `ocotp_params` captures SoC register geometry and timing programming strategy; `imx_ocotp_read()` handles read-locked `0xBADABADA` values and clears controller error flags; `imx_ocotp_write()` performs timing setup, unlock sequencing, banked/non-banked data writes, and post-write shadow reload; `imx_ocotp_fixup_dt_cell_info()` aligns DT cells and installs MAC post-processing.

Dependencies/integration: MMIO + clock-backed provider with per-compatible parameters. Registers `imx-ocotp` and imports legacy fixed cells.

Risks/study notes: write flow is hardware-sensitive and irreversible; timing depends on `clk_get_rate()`. Shared global `imx_ocotp_nvmem_config` is mutated in probe. Read/write paths are serialized by `ocotp_mutex`.
