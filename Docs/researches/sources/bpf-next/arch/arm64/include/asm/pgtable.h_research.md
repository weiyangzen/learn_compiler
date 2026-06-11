# Research: sources/bpf-next/arch/arm64/include/asm/pgtable.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/pgtable.h`
Purpose: main arm64 page-table manipulation layer. Important areas are PTE barrier emission for walker/speculation safety, PA<->PTE conversion including 52-bit PA handling, PTE permission/dirty/young helpers, `POR_EL0` pkey access checks, cache/MTE tag sync on executable or tagged mappings, swap-entry encoding, runtime folding for upper levels, and the public PTE API with optional `CONFIG_ARM64_CONTPTE` contiguous-entry management. Integration: this is the arch contract used by core MM; risks are subtle ordering rules, preserving hardware dirty/AF state during atomic updates, correct handling of present-invalid encodings, and the intentional but tricky leakage of `PTE_CONT` through getters.
