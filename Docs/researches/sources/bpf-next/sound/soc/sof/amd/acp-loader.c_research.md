# Research: sources/bpf-next/sound/soc/sof/amd/acp-loader.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/acp-loader.c`
- Purpose: firmware block staging and pre-run DMA/SHA transfer orchestration for ACP DSP firmware.
- Important symbols: `acp_dsp_block_{read,write}()`, `acp_dsp_pre_fw_run()`, `acp_sof_dsp_run()`, `acp_sof_load_signed_firmware()`, `configure_pte_for_fw_loading()`.
- Dependencies: PCI DMA-coherent allocation, SHA/DMA runners from `acp.c`, per-chip descriptor data, SOF firmware loader interfaces.
- Integration role: accumulates IRAM/DRAM/SRAM image fragments, builds scratch PTEs, launches SHA DMA to IRAM and plain DMA to DRAM/SRAM, optionally enables cache window, then frees staging buffers.
- Risks/study notes: buffer lifetime is manual and split across block-write and pre-run; size bookkeeping is incremental (`size + offset`), so malformed firmware sections could skew final lengths; signed-image path only loads code+data bins here.
