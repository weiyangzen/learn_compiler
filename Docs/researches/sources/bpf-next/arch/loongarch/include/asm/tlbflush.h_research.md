# Research: sources/bpf-next/arch/loongarch/include/asm/tlbflush.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/tlbflush.h`
- Purpose/keys: declares local and SMP-aware TLB flush APIs, with UP macros aliasing directly to local versions.
- Deps/role: public interface consumed by MMU, fault, and context-switch code.
- Risks/notes: split between local and global variants makes SMP correctness depend on implementations outside this header.
