# Research: sources/bpf-next/sound/soc/amd/ps/acp63.h

Source group: `group-004264-9f94a55703a0`
Grouped report: `Docs/researches/groups/group-004264-9f94a55703a0_research.md`

## `sources/bpf-next/sound/soc/amd/ps/acp63.h`
Purpose: common platform header for ACP6.3, ACP7.0, and ACP7.1 audio support on Pink Sardine-class systems. It centralizes register-range constants, IRQ/stream mapping, runtime limits, device context structs, and platform-ops dispatch.

Important symbols/configuration:
- Platform identity/range: `ACP_DEVICE_ID`, `ACP63_REG_START/END`, revision IDs `ACP63_PCI_REV` through `ACP72_PCI_REV`.
- Power/reset/timeouts: `ACP_SOFT_RESET_SOFTRESET_AUDDONE_MASK`, `ACP63_*PGFSM*`, `ACP70_*PGFSM*`, `ACP63_TIMEOUT`, `ACP70_TIMEOUT`, suspend delay constants.
- PDM capture config: DMA status/interrupt masks, SRAM/PTE/window offsets, period/buffer constraints, `ACP_DMIC_DEV`, `ACP63_DMIC_ADDR`.
- SoundWire config: manager counts, IRQ masks, ring-buffer/FIFO/PTE layout, stream-count limits, and period/buffer constraints.
- Stream/IRQ mapping macros are a key part of the file, e.g. `ACP63_SDW0_DMA_TX_IRQ_MASK(i)`, `ACP63_SDW1_DMA_IRQ_MASK(i)`, `ACP70_SDW1_DMA_RX_IRQ_MASK(i)`.
- Data structures define driver state: `pdm_stream_instance`, `pdm_dev_data`, `sdw_dma_dev_data`, `acp_sdw_dma_stream`, `union acp_sdw_dma_count`, `sdw_dma_ring_buf_reg`, `acp_hw_ops`, and the main `acp63_dev_data`.

Dependencies and integration role:
- Includes `linux/soundwire/sdw_amd.h` and `sound/acp63_chip_offset_byte.h`, so it sits at the intersection of ACP PCI code and AMD SoundWire support.
- `struct acp_hw_ops` abstracts revision-specific behavior; helper inlines (`acp_hw_init`, `acp_hw_deinit`, suspend/resume wrappers, etc.) dispatch through that ops table.
- `acp63_dev_data` is the shared per-device context linking MMIO base, child platform devices, SoundWire context, config flags, pad control state, and per-stream interrupt bookkeeping.

Risks:
- This header is configuration-dense; wrong revision handling could route IRQs or program register windows incorrectly across ACP63/70/71/72 variants.
- Stream arrays are revision- and instance-specific; callers must use the right array for the active `acp_rev`.
- Many magic offsets and IRQ-bit formulas assume exact hardware layout from the included offset header; they are brittle if reused outside these platforms.
- The inline wrappers return `-EOPNOTSUPP` when ops are absent, so callers must handle partially populated `hw_ops`.

Study notes:
- Read this file in layers: platform IDs and timing, then PDM constants, then SoundWire mapping, then the state structs and ops interface.
- The most important architectural concept is that one common context (`acp63_dev_data`) is paired with revision-specific `acp_hw_ops` to hide ACP63 vs ACP70+ differences.
