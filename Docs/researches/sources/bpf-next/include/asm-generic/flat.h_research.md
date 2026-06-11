# Research: sources/bpf-next/include/asm-generic/flat.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/flat.h`
- Purpose: helpers for FLAT binary relocation address loads/stores from user memory.
- Key symbols/config: `flat_get_addr_from_rp()`, `flat_put_addr_at_rp()`, with aligned `get_user/put_user` fast path gated by `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`.
- Dependencies/integration: depends on `linux/uaccess.h`; used by nommu FLAT loader code.
- Risks/study notes: usercopy failure becomes `-EFAULT`; behavior intentionally differs for arches with poor unaligned access.
