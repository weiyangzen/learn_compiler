# Research: sources/bpf-next/arch/riscv/kernel/cpu_ops.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/cpu_ops.c`
- Purpose: selects the active CPU bringup/hotplug backend at boot.
- Important symbols: global `cpu_ops`, `cpu_set_ops()`, default `cpu_ops_spinwait`, optional `cpu_ops_sbi`.
- Dependencies: SBI extension probing for HSM, `CONFIG_RISCV_BOOT_SPINWAIT`.
- Integration role: one-time backend choice used by SMP and hotplug code.
- Risks: if HSM is unavailable, system falls back to spinwait semantics, which other files describe as less robust for discontiguous hart IDs.
- Study notes: `cpu_ops` is `__ro_after_init`, so backend selection is frozen after init.
