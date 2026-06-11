# Research: sources/bpf-next/drivers/platform/x86/intel/speed_select_if/Kconfig

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/Kconfig`
Defines build-time switches for Intel Speed Select Technology support: user-facing `INTEL_SPEED_SELECT_INTERFACE` and helper `INTEL_SPEED_SELECT_TPMI`, with optional auto-selection of TPMI backend when `INTEL_TPMI` is enabled. This is configuration glue for a mixed MMIO/mailbox/TPMI subsystem; the main study point is that backend composition is intentionally split so legacy and TPMI paths can coexist.
