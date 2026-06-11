# Research: sources/bpf-next/drivers/platform/x86/amd/pmc/mp2_stb.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmc/mp2_stb.c`
- Purpose: MP2-based STB dump path for previous-boot data using a dedicated PCI device and DMA buffer.
- Key symbols/config: command/response bitfield structs model the MP2 protocol; `amd_mp2_process_cmd()` validates magic/length, allocates coherent DMA memory, issues command `VALID_MSG`, and copies the dump into `mp2->stbdata`; debugfs entry is `stb_read_previous_boot`.
- Dependencies/integration: initialized/deinitialized from PMC core, uses BAR2 MMIO, DMA coherent memory, `readl_poll_timeout()`, and `pcim_*` helpers.
- Risks/study notes: `filp->private_data` points to cached dump memory and data is reused across opens once captured; supported sizes are only 2 KiB or 16 KiB; failure path depends on devres-group cleanup in `amd_mp2_stb_deinit()`.
