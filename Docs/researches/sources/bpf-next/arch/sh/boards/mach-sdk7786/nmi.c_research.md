# Research: sources/bpf-next/arch/sh/boards/mach-sdk7786/nmi.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-sdk7786/nmi.c`
Purpose: early-parameter-controlled FPGA NMI source selection. Important symbols: `nmi_mode_setup()` parses `early_param("nmi_mode", ...)`, and `sdk7786_nmi_init()` programs `NMISR` and `NMIMR` based on manual/aux/any/masked modes. Dependencies/integration: called during board setup after FPGA init. Risks/study: invalid parameter strings degrade to `NMI_MODE_UNKNOWN` and effectively mask sources after a warning.
