# Research: sources/bpf-next/tools/include/uapi/asm-generic/errno.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/uapi/asm-generic/errno.h`
- Purpose: extended generic Linux errno definitions beyond `errno-base.h`.
- Important symbols: `EDEADLK` through `EHWPOISON`, plus aliases like `EWOULDBLOCK`, `EDEADLOCK`, `EFSCORRUPTED`.
- Dependencies: `<asm-generic/errno-base.h>`.
- Integration role: canonical fallback errno namespace for arches without custom overrides.
- Risks/study notes: comments explicitly reserve `ENOSYS` as syscall-missing signaling, which matters for syscall wrapper design.
