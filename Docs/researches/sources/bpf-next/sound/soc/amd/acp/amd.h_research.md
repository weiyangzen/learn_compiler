# Research: sources/bpf-next/sound/soc/amd/acp/amd.h

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/amd.h`
- Purpose: core ACP hardware/software header for platform, DMA, machine-selection, and register helpers.
- Important symbols: instance IDs (`DMIC_INSTANCE`, `I2S_*_INSTANCE`), DMA window and FIFO constants, `struct acp_chip_info`, `struct acp_stream`, `struct acp_resource`, `struct snd_acp_hw_ops`, and inline wrappers like `acp_hw_init()` / `acp_get_byte_count()`.
- Dependencies/integration: included by almost every ACP C file in the subset; it is the central contract between PCI probe, platform DMA, per-revision drivers, and machine drivers.
- Risks: `acp_hw_dis_interrupts()` always returns `-EOPNOTSUPP` even if it successfully called the backend `dis_interrupts` op, so callers checking its return will falsely log failure; `DELAY_US` is defined twice in the same header.
- Study notes: `acp_chip_info` is the main state carrier across layers; watch `flag`, `is_pdm_config`, `is_i2s_config`, and `tdm_mode` because they steer most runtime branching.
