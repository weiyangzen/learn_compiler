# Research: sources/bpf-next/arch/loongarch/kernel/machine_kexec.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/machine_kexec.c`
Purpose: runtime kexec and crash-kexec orchestration, including staging relocation code, coordinating CPUs, and transforming segment lists into directly accessible virtual pointers. Important symbols are `machine_kexec_prepare`, `machine_kexec`, `machine_crash_shutdown`, `machine_shutdown`, `kexec_reboot`, and SMP helpers like `crash_smp_send_stop`. Dependencies include `relocate_new_kernel` blob from `relocate_kernel.S`, firmware args, crash dump helpers, CPU hotplug helpers, and kexec segment metadata. Integration role: architecture handoff from old kernel to new kernel or crash kernel. Risks/study notes: uses hard-coded “safe” low-memory staging addresses, rewrites `image->head` entries in place from physical to XKPRANGE virtual addresses, and prints command-line contents during reboot path.
