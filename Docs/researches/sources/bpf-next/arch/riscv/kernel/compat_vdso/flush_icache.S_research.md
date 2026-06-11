# Research: sources/bpf-next/arch/riscv/kernel/compat_vdso/flush_icache.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/flush_icache.S`
- Purpose: compat wrapper reusing the common `flush_icache` VDSO implementation.
- Important symbols: inherited from included source.
- Dependencies: `../vdso/flush_icache.S`.
- Integration role: ensures the compat VDSO exports a 32-bit callable icache flush helper.
- Risks: ABI details are hidden in the shared implementation.
- Study notes: another zero-logic include shim.
