# Research: sources/bpf-next/arch/loongarch/include/asm/tlb.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/tlb.h`
- Purpose/keys: low-level TLB op wrappers (`tlbclr`, `tlbflush`, probe/read/write/fill), invalidation opcode enum, specialized `invtlb*()` forms, and `tlb_flush()` integration with `mmu_gather`.
- Deps/role: bridges generic Linux TLB invalidation machinery with LoongArch instructions and fault handlers.
- Risks/notes: inline helpers use `BUILD_BUG_ON` to force constant-zero operands for specialized forms; opcodes are semantic contract with hardware and virtualization.
