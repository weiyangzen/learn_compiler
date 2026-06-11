# Research: sources/bpf-next/sound/soc/amd/ps/pci-ps.c

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/ps/pci-ps.c`
- Purpose: top-level PCI driver for AMD Pink Sardine ACP6.3/7.0/7.1/7.2 audio, responsible for MMIO bring-up, IRQ dispatch, ACPI-based device discovery, child platform-device creation, SoundWire manager hookup, and machine-driver registration.
- Important symbols/config: `snd_acp63_probe()`, `snd_acp63_remove()`, `acp63_irq_handler()`, `check_and_handle_sdw_dma_irq()`, `get_acp63_device_config()`, `create_acp63_platform_devs()`, `acp63_machine_register()`, PCI rev gates `ACP63_PCI_REV`..`ACP72_PCI_REV`, optional `CONFIG_SND_SOC_AMD_SOUNDWIRE`.
- Dependencies/integration: relies on `acp63.h` types/constants, `ps-common.c` via `acp63_hw_init_ops()`/`acp70_hw_init_ops()`, ACPI helpers, `sdw_amd_*` SoundWire core, ALSA period callbacks, and machine tables from `mach-config.h`. It instantiates `"acp_ps_pdm_dma"`, `"dmic-codec"`, `"amd_ps_sdw_dma"`, and the machine device.
- Risks/study notes: IRQ flow is split between hard IRQ and threaded IRQ, with DMA interrupts latched into per-stream arrays before `IRQ_WAKE_THREAD`; review stream-index mappings carefully because ACP63 and ACP70+ use different register/stream layouts. Cleanup paths are nontrivial and worth tracing for partial-probe failures, especially mixed PDM+SDW cases.
