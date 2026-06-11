# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_vp1041.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp1041.c`
- **Purpose/integration:** Board support for VP-1041 DVB-S/S2. Contains large STB0899 demod initialization tables/config, STB6100 tuner config, optional LNBP21 attach, and `vp1041_frontend_init()` to power/reset and assemble the frontend chain.
- **Risks/study notes:** The register tables are the most ABI-sensitive content in the Mantis subset; small changes can break tuning. Note the TS mode comment (`TSOUT 0x69 /* 0x0d for CAM */`) as a hint that CAM routing interacts with transport output configuration.
