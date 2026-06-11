# Research: sources/bpf-next/tools/include/uapi/linux/types.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/types.h`
- Purpose: exported fixed-width Linux type aliases plus endian-tagged integral types for userspace-visible headers.
- Important symbols: `__le16/__be16/__le32/__be32/__le64/__be64`, checksums `__sum16/__wsum`, aligned 64-bit aliases.
- Dependencies: `<asm-generic/int-ll64.h>`.
- Integration role: foundational type layer for nearly every UAPI header in this subset.
- Risks: `__bitwise` is annotation-only in userspace; it does not enforce endian correctness without extra tooling.
- Study notes: small but central; many ABI structs rely on `__aligned_u64` to preserve 32/64-bit compatibility.
