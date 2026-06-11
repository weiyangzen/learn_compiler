# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/mmu.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/mmu.h`
Purpose: Top-level 64-bit Book3S MMU configuration/state header, combining page-size definitions, hash/radix initialization hooks, and `mm_context_t`.

Important symbols/configuration: `struct mmu_psize_def`, `mmu_psize_defs[]`, process/partition table entry structs, `mm_context_t` with hash/radix-related state, helper accessors for hash slice context, `early_init_mmu*`, `setup_initial_memory_limit`, user-context/vsid helpers.

Dependencies: Includes `mmu-hash.h`; many feature/config branches for PKEY, SPAPR TCE, hash MMU, etc.

Integration role: Central MMU state definition consumed by architecture MM code, context allocation, early boot, and page-table allocators.

Risks: `mm_context_t` is hot-path shared state; layout changes ripple widely. Dual-mode hash/radix support means many helpers are meaningful only under certain configs.

Study notes: Think of this as the umbrella header tying hardware page sizes and Linux mm context together.
