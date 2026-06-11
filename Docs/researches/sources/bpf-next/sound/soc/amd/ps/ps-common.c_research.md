# Research: sources/bpf-next/sound/soc/amd/ps/ps-common.c

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/ps/ps-common.c`
- Purpose: shared ACP hardware ops for Pink Sardine families, covering power/reset/interrupt sequencing, pin-config decoding, suspend/resume, SoundWire wake handling, and deferred DMA period notification.
- Important symbols/config: `acp63_*` and `acp70_*` init/deinit helpers, `acp63_get_config()` vs `acp70_get_config()`, `snd_acp63_suspend()/resume()`, `snd_acp70_suspend()/resume()`, and exported initializers `acp63_hw_init_ops()` / `acp70_hw_init_ops()`.
- Dependencies/integration: fills `struct acp_hw_ops` consumed by the PCI driver; uses `acp63_dev_data` state fields like `sdw_en_stat`, saved pad-keeper/pulldown registers, and per-stream interrupt-status arrays that are consumed by the SDW DMA platform device.
- Risks/study notes: suspend logic has a special “leave ACP partially alive if SDW is enabled” path via `ACP_ZSC_DSP_CTRL`; that is central to wake/PME behavior. `handle_acp63_sdw_pme_event()` assumes `adata->sdw`/`pdev[]` are valid when wake-enable bits are set.
