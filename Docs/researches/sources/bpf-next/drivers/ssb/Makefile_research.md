# Research: sources/bpf-next/drivers/ssb/Makefile

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/Makefile`
- Purpose: build composition for the SSB subsystem.
- Important objects: core always includes `main.o`, `scan.o`, `driver_chipcommon.o`, `driver_chipcommon_pmu.o`; transport and optional core drivers are added via config-specific `ssb-$(CONFIG_...)` lines.
- Configuration mapping: `CONFIG_SSB` builds monolithic `ssb.o`; `CONFIG_SSB_DRIVER_MIPS`, `CONFIG_SSB_DRIVER_PCICORE`, `CONFIG_SSB_DRIVER_GPIO`, etc. directly control inclusion of their corresponding sources.
- Integration role: shows the static link-time architecture: bridge helpers (`b43_pci_bridge.o`, `bridge_pcmcia_80211.o`) are bundled into the SSB module rather than standalone modules.
- Risks: because many helpers are always linked once `CONFIG_SSB` is on, init/exit ordering inside `main.c` matters; optional objects may still expose symbols expected by embedded or host-specific code.
- Study notes: use this file to confirm whether a code path is conditionally compiled before tracing a call chain.
