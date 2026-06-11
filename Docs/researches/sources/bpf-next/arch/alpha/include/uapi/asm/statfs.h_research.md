# Research: sources/bpf-next/arch/alpha/include/uapi/asm/statfs.h

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/statfs.h`
- Purpose: forces Alpha `statfs` words to `__u32` even though the architecture is 64-bit.
- Dependencies/integration/risk/study notes: then pulls in `asm-generic/statfs.h`. The comment is the key study note: Alpha is treated as an ABI outlier here, so filesystem tooling must not assume “64-bit arch means 64-bit statfs words.”
