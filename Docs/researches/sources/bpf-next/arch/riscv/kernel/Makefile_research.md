# Research: sources/bpf-next/arch/riscv/kernel/Makefile

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/kernel/Makefile`
Build graph for the RISC-V kernel subdirectory. It sets special CFLAGS/AFLAGS/KASAN/FTRACE/FORTIFY handling for early alternative/cpufeature/SBI files, lists all built objects by config gate, and wires major subsystems such as VDSO, vector, SBI, compat, PM, KVM-adjacent pieces, and vendor extensions. Study point: `alternative.o`, `cpufeature.o`, and `sbi_ecall.o` are intentionally built `-mcmodel=medany` and optionally `-fno-pie` for MMU-off early patching constraints.
