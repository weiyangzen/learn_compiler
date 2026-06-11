# Research: sources/bpf-next/arch/s390/include/asm/page.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/page.h`
Foundational page/physical-memory header: hugepage sizing, storage key operations, page copy/clear, strong vs weak page-table typedefs, `__pa/__va` and KASLR/identity-base handling, folio/page conversions, and vm layout globals. Notable architecture-specific pieces are storage-key primitives (`sske`, `iske`, `rrbe`), `copy_page()` using `mvcl` with cache-bypass padding, and `struct vm_layout` carrying identity/KASLR offsets. Integration is everywhere in MM and low-level memory translation; primary risks are KASLR-dependent address translation correctness and mixing decompressor vs full-kernel `__pa/__va` rules.
