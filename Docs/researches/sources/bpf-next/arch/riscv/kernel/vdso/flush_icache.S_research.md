# Research: sources/bpf-next/arch/riscv/kernel/vdso/flush_icache.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vdso/flush_icache.S`
VDSO wrapper for instruction-cache flush. On SMP it issues `ecall` to `__NR_riscv_flush_icache`; on non-SMP it performs a local `fence.i` and returns zero.

It uses `vdso_lpad`, so the VDSO build expects landing-pad annotations for CFI-capable images. Integration role is a cheap userspace entrypoint for an arch-specific syscall. Risk is intentionally limited optimization: range parameters are ignored in the local path just like the syscall.
