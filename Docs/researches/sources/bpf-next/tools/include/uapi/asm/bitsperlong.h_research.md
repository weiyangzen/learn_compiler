# Research: sources/bpf-next/tools/include/uapi/asm/bitsperlong.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/uapi/asm/bitsperlong.h`
- Purpose: arch-dispatch wrapper selecting the right `bitsperlong.h`.
- Important symbols: preprocessor `#if` ladder over known architectures, generic fallback.
- Dependencies: per-arch UAPI headers under `arch/*/include/uapi/asm/`.
- Integration role: ensures `__BITS_PER_LONG` matches the active target architecture when tools use in-tree UAPI includes.
- Risks/study notes: unsupported or newly added architectures fall back to generic logic, which may be wrong unless that generic path is sufficient.
