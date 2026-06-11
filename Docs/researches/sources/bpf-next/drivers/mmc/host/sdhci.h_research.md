# Research: sources/bpf-next/drivers/mmc/host/sdhci.h

Source group: `group-002326-0d0d3f69ac2e`
Grouped report: `Docs/researches/groups/group-002326-0d0d3f69ac2e_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci.h`
- Purpose: register map, bit definitions, ADMA descriptor layouts, quirk/flag enums, `struct sdhci_host`, `struct sdhci_ops`, MMIO accessors, and core API prototypes for the SDHCI subsystem.
- Important symbols: register offsets such as `SDHCI_PRESENT_STATE`, `SDHCI_HOST_CONTROL`, `SDHCI_HOST_CONTROL2`, `SDHCI_INT_*`, `SDHCI_CAPABILITIES*`; descriptor constants like `SDHCI_ADMA2_*`; host feature flags like `SDHCI_USE_ADMA`, `SDHCI_AUTO_CMD23`; large quirk catalogs `SDHCI_QUIRK_*` and `SDHCI_QUIRK2_*`.
- Configuration role: this header defines almost all ABI between the core and platform drivers. The size/layout of `struct sdhci_host`, callback surface in `struct sdhci_ops`, and compile-time behavior around `CONFIG_PM`, `CONFIG_MMC_SDHCI_IO_ACCESSORS`, LEDs, and external DMA are centralized here.
- Dependencies: generic kernel types, MMIO helpers, IRQ types, LEDs, scatterlists, and MMC host definitions. Accessors optionally dispatch through vendor-provided read/write hooks.
- Integration role: platform drivers embed private data behind `sdhci_priv(host)` and populate `sdhci_ops`; the core consumes quirk bits and flags defined here to specialize behavior without platform-specific branching in most call sites.
- Risks: this file is deceptively central. Mis-setting a quirk or flag changes core behavior globally for a host. Several fields are mutable state shared across IRQ/thread/work/timer contexts, so lock/ownership expectations from the core must be preserved by platform callbacks.
- Study notes: use this as the decoder ring for `sdhci.c`. The quirk comments are especially important because much of the core is branchy and only understandable when mapped back to these definitions.
