# Research: sources/bpf-next/arch/riscv/include/asm/cpu_ops_sbi.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/cpu_ops_sbi.h`
Provides SBI-specific CPU operations declarations and `struct sbi_hart_boot_data` carrying hart-local `tp` and `sp` boot pointers. It is the SBI backend contract for the generic `cpu_operations` layer.
