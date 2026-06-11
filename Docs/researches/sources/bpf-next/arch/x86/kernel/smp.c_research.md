# Research: sources/bpf-next/arch/x86/kernel/smp.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/smp.c`
- Purpose: core SMP runtime interrupt/reboot helpers and exported `smp_ops` implementation for stopping CPUs and servicing SMP IPIs.
- Important symbols/config: `native_stop_other_cpus()`, `sysvec_reboot`, `sysvec_reschedule_ipi`, `sysvec_call_function`, `sysvec_call_function_single`, global `smp_ops`; boot param `nonmi_ipi`.
- Dependencies: APIC IPI send/EOI, NMI registration, virtualization emergency shutdown, `cpus_stop_mask`, kexec helpers.
- Integration role: provides architecture hooks used by reboot/kexec/hotplug and generic SMP call-function/reschedule infrastructure.
- Risks/study notes: stop logic is intentionally best-effort and races with late-arriving NMIs; kexec path has special handling for offline CPUs in `mwait_play_dead()`; disabling local APIC happens only after stop attempts and local machine-check cleanup.
