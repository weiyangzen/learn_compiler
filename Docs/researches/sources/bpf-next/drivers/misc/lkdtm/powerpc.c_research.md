# Research: sources/bpf-next/drivers/misc/lkdtm/powerpc.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/lkdtm/powerpc.c`
- Purpose: PowerPC-specific LKDTM test for SLB multihit recovery in ppc64 hash-MMU mode.
- Important symbols/config: raw SLB insertion helpers `insert_slb_entry()` and `insert_dup_slb_entry_0()`; crashtype `PPC_SLB_MULTIHIT`; only exposed when `CONFIG_PPC_64S_HASH_MMU` adds the category in `core.c`.
- Dependencies: PowerPC MMU internals (`mmu_psize_defs`, `mk_vsid_data`, `mk_esid_data`, `radix_enabled()`), `vmalloc`, `kmalloc`, and inline assembly.
- Integration role: arch-specialized category plugged into LKDTM only on supported builds.
- Risks: deeply architecture-specific, uses preemption disable and manual SLB manipulation; failure to recover is catastrophic by design.
- Study notes: `lkdtm_PPC_SLB_MULTIHIT()` runs three injection paths and expects the machine to survive all of them in hash mode; radix mode reports `XFAIL`.
