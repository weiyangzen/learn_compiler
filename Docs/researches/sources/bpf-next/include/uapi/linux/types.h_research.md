# Research: sources/bpf-next/include/uapi/linux/types.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/types.h`
Core Linux UAPI type definitions layered atop `<asm/types.h>` and `<linux/posix_types.h>`. Important pieces are optional `__s128`/`__u128`, sparse-oriented `__bitwise` tagging, endian-qualified types (`__le16`, `__be32`, etc.), checksums (`__sum16`, `__wsum`), and 8-byte-aligned ABI-safe types (`__aligned_u64`, etc.). Integration role is foundational across almost all UAPI headers. Risks are ABI/alignment issues if consumers substitute plain 64-bit fields for aligned variants, and semantic loss if endian/bitwise annotations are ignored in tooling.
