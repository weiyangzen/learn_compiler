# Research: sources/bpf-next/arch/riscv/include/asm/mman.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/mman.h`
Provides `arch_calc_vm_prot_bits()`, forcing `PROT_WRITE` to imply `VM_READ|VM_WRITE` except that bare `VM_WRITE` is reserved for shadow stack semantics. This is small but user-ABI relevant for mmap permission translation.
