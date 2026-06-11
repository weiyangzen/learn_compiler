# Research: sources/bpf-next/arch/riscv/kernel/alternative.c

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/kernel/alternative.c`
Runtime instruction-alternative application for boot, modules, and VDSO. It gathers vendor/manufacturer IDs via CSR or SBI, dispatches to cpufeature and vendor errata patch functions, adjusts relocated `jal` and `auipc+jalr` immediates inside copied alternative blocks, and applies `.alternative` sections from kernel and VDSO. Dependencies include text patching, section lookup, VDSO ELF metadata, SBI, and vendor errata hooks; high-risk area is relocation fixup correctness because alternative code moves relative to original call sites.
