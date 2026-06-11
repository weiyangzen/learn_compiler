# Research: sources/bpf-next/tools/include/uapi/asm/errno.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/uapi/asm/errno.h`
- Purpose: arch-dispatch wrapper for errno definitions.
- Important symbols: include routing for x86, powerpc, sparc, alpha, mips, parisc, else generic errno.
- Dependencies: per-arch errno headers or `<asm-generic/errno.h>`.
- Integration role: preserves architecture-specific errno namespaces where they differ from generic values.
- Risks/study notes: correctness depends on matching the actual toolchain target macro set.
