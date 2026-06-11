# Research: sources/bpf-next/arch/riscv/kernel/head.h

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/head.h`
- Purpose: small interface for early boot code shared with C sources.
- Important symbols: `hart_lottery`, `setup_vm()`, optional spinwait boot arrays.
- Dependencies: `CONFIG_RISCV_BOOT_SPINWAIT`.
- Integration role: bridges `head.S` and C helpers such as VM setup and spinwait data publication.
- Risks: none local.
- Study notes: the declared arrays are indexed by hartid in spinwait mode, matching the warning in `cpu_ops_spinwait.c`.
