# Research: sources/bpf-next/arch/riscv/kernel/cpu_ops_sbi.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/cpu_ops_sbi.c`
- Purpose: SBI HSM-backed CPU start/stop/status implementation.
- Important symbols: `sbi_hsm_hart_start/stop/get_status`, `sbi_cpu_start()`, `sbi_cpu_stop()`, `sbi_cpu_is_stopped()`, `boot_data[NR_CPUS]`.
- Dependencies: SBI ecall interface, `secondary_start_sbi` entry, per-CPU hart mapping, `task_pt_regs()`.
- Integration role: used when `cpu_ops` selects the SBI backend for ordered secondary boot and CPU hotplug.
- Risks: boot data ordering relies on paired `smp_mb()` calls; wrong ordering would expose stale task/stack pointers to secondaries.
- Study notes: boot data is per logical CPU so parallel hotplug requests do not trample a single shared handoff area.
