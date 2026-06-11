# Research: sources/bpf-next/arch/riscv/include/asm/vendor_extensions.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/vendor_extensions.h`
Generic vendor-extension registry and query helpers. It defines bitmap container types, per-vendor extension tables, alternative-space encoding offset `RISCV_VENDOR_EXT_ALTERNATIVES_BASE`, and likely/unlikely accessors for all-CPU or per-CPU queries. Integration role is the bridge between parsed vendor ISA data and alternative/runtime feature tests; study point is the deliberate offsetting so vendor extensions do not collide with errata keys.
