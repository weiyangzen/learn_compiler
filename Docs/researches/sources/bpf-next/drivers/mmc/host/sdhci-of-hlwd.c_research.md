# Research: sources/bpf-next/drivers/mmc/host/sdhci-of-hlwd.c

Source group: `group-002323-f96ddd16c255`
Grouped report: `Docs/researches/groups/group-002323-f96ddd16c255_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-of-hlwd.c`
Purpose: tiny OF driver for the Nintendo Wii “Hollywood” SDHCI controller.

Important symbols/configuration:
- The only real quirk is write pacing: `sdhci_hlwd_writel/writew/writeb()` call the big-endian byte-swapped helpers and then delay `5us`.
- `sdhci_hlwd_ops` uses `sdhci_be32bs_*` accessors and otherwise standard SDHCI operations.
- `sdhci_hlwd_pdata` sets DMA-address/size quirks for 32-bit hardware.

Dependencies/integration:
- Very thin wrapper over `sdhci-pltfm`; probe is just `sdhci_pltfm_init_and_add_host()`.
- DT binding is a single compatible: `"nintendo,hollywood-sdhci"`.

Risks:
- The mandatory post-write delay is the hardware workaround; removing or reducing it likely causes unstable register programming.
- There is no device-specific reset/tuning/PM logic beyond generic platform PM ops.

Study notes:
- This file is mostly valuable as an example of a minimal SDHCI platform driver with endian/write-timing quirks.
- The hardware contract is explicit: “delay after every write or things go horribly wrong.”
