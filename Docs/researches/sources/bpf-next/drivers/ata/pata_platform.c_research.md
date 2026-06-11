# Research: sources/bpf-next/drivers/ata/pata_platform.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_platform.c`
Generic platform PATA helper and standalone platform driver for simple non-DMA ATA mappings. The key export is `__pata_platform_probe()`, which maps I/O or MMIO CMD/CTL resources, optional IRQ, applies register shifting through `pata_platform_setup_port()`, and uses `pata_platform_set_mode()` to force already-configured PIO operation rather than programming timings. Dependencies are libata SFF, `linux/ata_platform.h`, resource mapping helpers, and optionally platform data `struct pata_platform_info`; integration is both an exported helper for wrappers and a plain `platform:pata_platform` driver. Risks/study notes: no real timing programming occurs here, so correctness depends on firmware/board setup; if IRQ is absent the driver silently falls back to polling.
