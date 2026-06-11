# Research: sources/bpf-next/arch/x86/kernel/cpu/umc.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/umc.c`
Registers the UMC vendor with minimal legacy-model naming only. The main symbol is `umc_cpu_dev`, which defines vendor strings and family-4 model names `U5D`/`U5S`. Dependencies are only `cpu.h` registration and generic processor definitions. Integration role is identification/reporting for old UMC chips; risk surface is minimal because there is no special init path. Study note: this is pure metadata, useful only when mapping legacy CPU IDs to names.
