# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/mmu-hash.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/mmu-hash.h`
Purpose: Core architectural definitions for 64-bit hash-MMU, covering SLB, HPTE formats, VSID hashing, hash insertion interfaces, and per-mm hash context structures.

Important symbols/configuration: SLB/HPTE bitfields, `struct mmu_hash_ops`, `struct hash_pte`, `mmu_psize_defs` helpers, `hpte_encode_*`, `hpt_vpn`, `hpt_hash`, VSID scrambling constants, context range macros, `struct hash_mm_context`, `get_vsid`, `get_kernel_context`, `mk_esid_data`, `mk_vsid_data`.

Dependencies: Page definitions, slice/task-size headers, CPU/MMU feature checks.

Integration role: Architectural backbone for all 64-bit hash page-table and TLB code, including address-space segmentation and virtual-to-VSID derivation.

Risks: VSID/context math is fundamental and subtle; comments note avoidance of VSID 0 and context-space edges. `VA_BITS` and context sizing interact with hardware and GPU constraints.

Study notes: This is the most concept-dense MMU header here; understanding VSID generation and segment sizing is prerequisite for the hash codepath.
