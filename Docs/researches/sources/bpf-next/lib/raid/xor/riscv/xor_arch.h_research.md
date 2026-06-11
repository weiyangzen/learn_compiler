# Research: sources/bpf-next/lib/raid/xor/riscv/xor_arch.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/riscv/xor_arch.h`
- RISC-V XOR arch policy: always registers generic scalar backends and adds RVV if `CONFIG_RISCV_ISA_V` and `has_vector()` are true.
- This is a benchmarked registration path, not a forced selection path.
