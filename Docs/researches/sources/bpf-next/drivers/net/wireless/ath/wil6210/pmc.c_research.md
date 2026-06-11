# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/pmc.c

Source group: `group-002769-12e6232bbbb0`
Grouped report: `Docs/researches/groups/group-002769-12e6232bbbb0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/pmc.c`
- Implements PMC debug capture buffer allocation, firmware control, and userspace readout.
- `wil_pmc_alloc()` allocates a coherent “p-ring” plus per-descriptor coherent buffers, initializes descriptor ownership/length fields, seeds data buffers with `PCM_DATA_INVALID_DW_VAL | index`, and sends `WMI_PMC_ALLOCATE`. `wil_pmc_free()` optionally sends `WMI_PMC_RELEASE` and frees all DMA memory.
- Depends on DMA coherent APIs, WMI PMC commands, main VIF MID, `struct pmc_ctx` stored in `wil6210_priv`, and debugfs file ops exposed by `debugfs.c`.
- Integration role is purely diagnostic: it feeds `pmccfg`, `pmcdata`, and `pmcring`.
- Risks: temporary DMA-mask downgrade to 32-bit is a hardware workaround; partial allocation cleanup is manual; reading exposes raw coherent buffers without transformation, so userspace must understand the descriptor layout.
- Study notes: `wil_pmc_read()` treats the capture as a flat file over descriptor-sized slots; `wil_pmc_llseek()` clamps seeks to total capture size.
