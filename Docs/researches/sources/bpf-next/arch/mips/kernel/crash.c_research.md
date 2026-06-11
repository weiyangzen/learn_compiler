# Research: sources/bpf-next/arch/mips/kernel/crash.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/crash.c`
- Purpose: crash/kexec shutdown coordination, especially SMP CPU stop and register capture.
- Important symbols: `crashing_cpu`, `cpus_in_crash`, `crash_shutdown_secondary`, `crash_kexec_prepare_cpus`, `crash_smp_send_stop`, `default_machine_crash_shutdown`.
- Dependencies/integration: hooks into panic/kexec flow, `crash_save_cpu`, SMP IPIs, per-CPU online state, and `kexec_ready_to_reboot`.
- Risks/study notes: secondary CPUs busy-wait until reboot-ready; partial register fallback logic uses IRQ regs or top-of-stack regs, so captured state may be approximate.
