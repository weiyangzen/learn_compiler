# Research: sources/bpf-next/arch/loongarch/kernel/paravirt.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/paravirt.c`
Purpose: KVM paravirtual features for IPIs, steal time, preempt hinting, and spinlock static keys. Important symbols are `kvm_para_available`, `kvm_arch_para_features`, `pv_ipi_init`, `pv_time_init`, `paravt_steal_clock`, and per-CPU `steal_time`; IPI send paths batch logical CPUs into up to 128-bit clusters for hypercalls. Dependencies include cpucfg KVM signature/feature fields, static keys/calls, reboot notifier, hotplug state callbacks, and native `mp_ops`. Integration role: replaces selected SMP/time operations when running under KVM hypervisor support. Risks/study notes: steal-time page must not cross a page boundary; `pv_send_ipi_mask` relies on logical CPU numbering locality for batching and silently falls back to smaller groups.
