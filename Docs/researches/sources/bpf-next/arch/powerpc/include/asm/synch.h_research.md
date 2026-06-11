# Research: sources/bpf-next/arch/powerpc/include/asm/synch.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/synch.h`
- Barrier and synchronization primitive header for PowerPC.
- It declares `do_lwsync_fixups()`, provides inline `eieio()`, `isync()`, and `ppc_after_tlbiel_barrier()`, and defines asm-string macros `LWSYNC`, `PPC_ACQUIRE_BARRIER`, `PPC_RELEASE_BARRIER`, and atomic entry/exit barriers based on SMP and CPU family.
- Dependencies are `cputable.h`, feature fixups, and PPC opcode macros. Integration is pervasive: spinlocks, atomics, MMU invalidation, and any low-level ordering-sensitive code use these definitions.
- Risks/study notes: semantics vary by CPU/config (`mbar` for BookE, `sync` fallback on some cores, feature-fixup sections for `lwsync`), so this header is central when auditing ordering bugs or generated asm.
