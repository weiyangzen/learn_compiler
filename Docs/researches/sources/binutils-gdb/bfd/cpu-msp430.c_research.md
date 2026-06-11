# Research: sources/binutils-gdb/bfd/cpu-msp430.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-msp430.c`
Purpose: MSP430 family metadata with a compatibility rule that always prefers the larger `mach`. Important symbols: `compatible`, `bfd_msp430_arch`, and `arch_info_struct[]` covering many device classes plus `MSP430X`. Dependencies/integration: standard arch chain used by MSP430 object support. Risks/study notes: this monotonic compatibility model assumes later/larger machines are supersets; if an ISA quirk breaks that assumption, bugs would surface here.
