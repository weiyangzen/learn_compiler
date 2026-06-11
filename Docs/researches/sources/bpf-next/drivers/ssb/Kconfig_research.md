# Research: sources/bpf-next/drivers/ssb/Kconfig

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/Kconfig`
- Purpose: Kconfig surface for Sonics Silicon Backplane support and its host/core subdrivers.
- Important symbols: top-level `SSB`, transport selectors `SSB_PCIHOST`, `SSB_PCMCIAHOST`, `SSB_SDIOHOST`, SoC mode `SSB_HOST_SOC`, internal helpers `SSB_SPROM`, `SSB_BLOCKIO`, `SSB_EMBEDDED`, and core drivers like `SSB_DRIVER_PCICORE`, `SSB_DRIVER_MIPS`, `SSB_DRIVER_GPIO`, `SSB_DRIVER_GIGE`.
- Dependency structure: host support is gated by bus availability (`PCI`, `PCMCIA`, `MMC`); embedded features require `SSB_DRIVER_MIPS`; GPIO IRQ-domain support is auto-selected only when embedded.
- Integration role: controls which objects in `drivers/ssb/Makefile` get linked and which code paths in files such as `driver_gpio.c`, `driver_pcicore.c`, and `embedded.c` are compiled.
- Risks: several options assume narrow hardware topologies, especially `SSB_EMBEDDED`, `SSB_PCICORE_HOSTMODE`, and MIPS-specific paths. Misconfiguration can compile code that expects unavailable bus plumbing or omit SPROM support needed by host drivers.
- Study notes: this menu explains the architecture split well: host transport, on-chip cores, and embedded-only platform glue are all separate toggles.
