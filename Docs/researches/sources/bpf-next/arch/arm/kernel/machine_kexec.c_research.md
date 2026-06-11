# Research: sources/bpf-next/arch/arm/kernel/machine_kexec.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/machine_kexec.c`
- Purpose: ARM kexec/crash-kexec machine transition support.
- Important symbols/config: `machine_kexec_prepare()`, `machine_crash_shutdown()`, `machine_kexec()`, crash-stop helper `crash_smp_send_stop()`, relocation metadata population via `struct kexec_relocate_data`.
- Dependencies: memblock/idmap validation, OF DT magic detection, SMP stop machinery, relocation stub `relocate_new_kernel`.
- Integration role: validates target segments, stops other CPUs for crash paths, copies relocation code into control page, and jumps through `soft_restart()`.
- Risks: requires reliable CPU hotplug support on SMP; BUG_ON if more than one CPU remains online at handoff; DTB detection is heuristic by header magic in segment buffers.
- Study notes: `kernel_r2` defaults to ATAGS offset relative to zImage start but is overridden if a segment contains a DTB.
