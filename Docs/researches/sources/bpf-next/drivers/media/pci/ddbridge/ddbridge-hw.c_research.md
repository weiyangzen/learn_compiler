# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-hw.c

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-hw.c`
- Purpose: hardware description table for `ddbridge` devices. It defines register maps, board capability descriptors, and PCI/subsystem-ID matching.
- Important symbols: `octopus_map`; many `struct ddb_info` instances (`ddb_octopus`, `ddb_v7`, `ddb_ct2_8`, `ddb_s2x_48`, `ddb_ci_s2_pro_a`, etc.); `ddb_device_ids[]`; `get_ddb_info()`.
- Configuration role: `ddb_info` entries encode port counts, I2C masks, board control register patterns, temp/fan/LED presence, transport quirks (`TS_QUIRK_SERIAL`, `TS_QUIRK_REVERSED`, `TS_QUIRK_ALT_OSC`), and MCI/MAX-specific topology.
- Dependencies/integration: consumed very early in probe by `ddbridge-main.c` and later throughout `ddbridge-core.c` for port probing, DMA/IRQ layout, temperature monitoring, and attach policy.
- Risks/study notes: this file is effectively the board-support matrix. Incorrect `ddb_info` values would mis-map ports or select wrong frontend paths even if PCI probing succeeds.
