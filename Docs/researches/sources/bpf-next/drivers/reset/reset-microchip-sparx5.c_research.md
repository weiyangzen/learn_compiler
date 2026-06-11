# Research: sources/bpf-next/drivers/reset/reset-microchip-sparx5.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-microchip-sparx5.c`
Purpose: Early switch-core reset driver for Microchip Sparx5/LAN966x, modeled as a reset provider whose actual `.reset` callback is a no-op because the reset is executed during probe.

Important symbols/configuration: `struct reset_props` describes which CPU-protect bit must be set and which reset register/bit to pulse; `sparx5_switch_reset()` protects the core, triggers reset, and polls for completion. LAN966x uses special local syscon mapping to support device removal.

Dependencies/integration: Platform driver needing a `cpu-syscon` phandle and one MMIO resource; registered at `postcore_initcall()` to run very early.

Risks/study notes: The functional reset side effect happens at probe, not when consumers call `.reset`, so the registered controller is largely a marker/provider after initialization. That is a non-obvious integration contract.
