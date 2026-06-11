# Research: sources/bpf-next/drivers/platform/x86/amd/pmc/mp1_stb.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmc/mp1_stb.c`
- Purpose: MP1 Smart Trace Buffer support, exposing debugfs readers for direct FIFO reads and newer spill-to-DRAM formats.
- Key symbols/config: module params `enable_stb` and `dump_custom_stb`; v1 path reads `FIFO_SIZE` words from `AMD_STB_PMI_0`; v2 path uses SMU S2D messages, DRAM mapping, and an optional enhanced firmware reporting mode.
- Dependencies/integration: called from PMC core through `amd_stb_s2d_init()`, uses `amd_pmc_send_cmd()` with alternate message-port offsets, registers debugfs `stb_read`.
- Risks/study notes: message-port switching (`dev->msg_port = MSG_PORT_S2D`) is stateful and must be restored; several SMU commands ignore return values when fetching physical address pieces; data handling differs sharply between older FIFO and newer ring/DRAM modes.
