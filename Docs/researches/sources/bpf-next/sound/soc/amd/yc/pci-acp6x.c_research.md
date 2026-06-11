# Research: sources/bpf-next/sound/soc/amd/yc/pci-acp6x.c

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/amd/yc/pci-acp6x.c`
Purpose: PCI root driver for Yellow Carp ACP6x that powers the block up, resets it, interprets `ACP_PIN_CONFIG`, creates child platform devices, and services the shared ACP interrupt. Important symbols are `acp6x_init()/deinit()`, `snd_acp6x_probe()`, `acp6x_irq_handler()`, and the `acp6x_dev_data` child-device array; dependencies are PCI, PM runtime, `snd_amd_acp_find_config()`, and the three child drivers. Risks/study notes: child-device creation is gated by magic pin-config values; the IRQ handler assumes `pdev[0]` is meaningful when the PDM interrupt fires; and some strings/comments still say `ACP3x`, suggesting code lineage rather than a clean ACP6x-specific implementation.
