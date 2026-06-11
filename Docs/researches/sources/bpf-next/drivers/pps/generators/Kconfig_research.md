# Research: sources/bpf-next/drivers/pps/generators/Kconfig

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/generators/Kconfig`
Purpose: config menu for PPS signal generators rather than PPS consumers. Important configuration: `PPS_GENERATOR`, `PPS_GENERATOR_DUMMY`, and Intel-specific `PPS_GENERATOR_TIO` gated on `X86 && CPU_SUP_INTEL`. Integration/risk/study notes: this is a separate subsystem from regular PPS sources, reflected in different core files and device class naming.
