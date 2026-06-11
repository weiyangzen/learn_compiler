# Research: sources/bpf-next/include/uapi/linux/fadvise.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fadvise.h`
- Purpose: exports POSIX file access advice constants for `posix_fadvise`.
- Important symbols: `POSIX_FADV_*`, with architecture-specific renumbering of `DONTNEED` and `NOREUSE` on `__s390x__`.
- Dependencies/integration/risk: no external includes; this is pure numeric ABI. The s390x exception is the key study note because code must not assume the usual Linux values on all architectures.
