# Research: sources/bpf-next/arch/x86/kernel/cpu/resctrl/Makefile

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/Makefile`
- Purpose: build rules for x86 `resctrl`.
- Important symbols/config: `CONFIG_X86_CPU_RESCTRL` gates `core.o`, `rdtgroup.o`, `monitor.o`, `ctrlmondata.o`; `CONFIG_X86_CPU_RESCTRL_INTEL_AET` adds `intel_aet.o`; `CONFIG_RESCTRL_FS_PSEUDO_LOCK` adds `pseudo_lock.o`.
- Dependencies/integration: `CFLAGS_pseudo_lock.o = -I$(src)` exists specifically so `define_trace.h` can recursively include the local trace header.
- Risks/study notes: this file exposes the feature split clearly: base resctrl, optional Intel AET telemetry, optional pseudo-locking.
