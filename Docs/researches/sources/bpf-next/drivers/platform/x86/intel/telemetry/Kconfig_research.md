# Research: sources/bpf-next/drivers/platform/x86/intel/telemetry/Kconfig

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/telemetry/Kconfig`
Enables the older Intel SoC telemetry stack, gated on `X86_64`, `MFD_INTEL_PMC_BXT`, and `INTEL_PUNIT_IPC`. This is clearly Apollo Lake-era platform support rather than the newer PMT stack; study note is that dependencies reveal tight coupling to PMC and P-Unit IPC infrastructure.
