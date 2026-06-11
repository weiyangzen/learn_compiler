# Research: sources/bpf-next/drivers/nvmem/imx-ocotp-ele.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/imx-ocotp-ele.c`
Purpose: read-only i.MX9 OCOTP/ELE fuse provider with per-word fuse-type filtering.

Important symbols: `ocotp_devtype_data` embeds fuse-region maps; `imx_ocotp_fuse_type()` classifies words as FSB/ELE/ECC/invalid; `imx_ocotp_reg_read()` zero-fills ELE or invalid regions and masks ECC words to 16 bits; `imx_ocotp_fixup_dt_cell_info()` rounds cell raw length to 4 bytes and installs MAC-address byte-swapping post-processing.

Dependencies/integration: MMIO-backed provider with `add_legacy_fixed_of_cells = true`, using DT match data for region maps and total size.

Risks/study notes: reads allocate a temporary rounded buffer to honor sub-word offsets. The provider intentionally hides ELE-owned words by returning zero, so consumers must not assume physical fuse visibility equals logical visibility.
