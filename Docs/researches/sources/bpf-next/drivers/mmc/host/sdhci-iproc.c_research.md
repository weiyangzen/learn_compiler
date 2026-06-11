# Research: sources/bpf-next/drivers/mmc/host/sdhci-iproc.c

Source group: `group-002321-45bbcac7b859`
Grouped report: `Docs/researches/groups/group-002321-45bbcac7b859_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-iproc.c`
- Purpose: Broadcom iProc/Arasan SDHCI platform driver supporting several SoC variants, including 32-bit-register-only integrations with write-shadow workarounds and missing-capability overrides.
- Important symbols/configuration: `struct sdhci_iproc_data` supplies per-variant `sdhci_pltfm_data`, synthetic caps/caps1, extra MMC caps, and whether hardware capability registers are incomplete. `struct sdhci_iproc_host` stores shadow copies for `BLOCK_SIZE/BLOCK_COUNT` and `TRANSFER_MODE/COMMAND` to avoid the Arasan back-to-back write bug. Variant tables include `iproc_cygnus_data`, `bcm2835_data`, `bcm2711_data`, and `bcm7211a0_data`.
- Dependencies: SDHCI platform layer, OF/ACPI match tables, optional clock framework, and MMC OF parsing.
- Integration role: Selects variant quirks/ops from firmware match data, optionally injects synthetic capabilities, and provides 32-bit accessor shims where the integration cannot safely perform narrow writes.
- Risks: Shadow-register correctness is critical; commands rely on delayed emission of block and transfer state. Some variants intentionally ignore hardware caps and substitute hard-coded values, so maintenance must keep tables aligned with real silicon behavior. BCM2711 minimum clock is artificially raised to avoid hangs when the core/bus clock gap is too large.
- Study notes: Separate the transport quirk (`sdhci_iproc_32only_ops`) from the variant policy tables. The most distinctive logic is the command/block shadowing workaround for successive writes to the same 32-bit word.
