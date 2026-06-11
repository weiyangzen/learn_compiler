# Research: sources/bpftrace/src/stdlib/include/asm/riscv/types.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/riscv/types.h`
Purpose: minimal RISC-V UAPI type header. Important symbols: only includes `asm-generic/int-ll64.h`. Integration role: selects the standard `int-ll64` data model for higher-level Linux type headers. Risks/study notes: no RISC-V-specific extensions here; ABI sensitivity is entirely delegated to the generic header.
