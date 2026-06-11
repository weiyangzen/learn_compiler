# Research: sources/bpf-next/arch/mips/include/uapi/asm/errno.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/errno.h`
- MIPS-specific errno number assignments layered on top of generic base errors.
- Important features: non-generic numbering, aliases such as `EWOULDBLOCK`, filesystem aliases like `EFSCORRUPTED`, and high-valued `EDQUOT`.
- Risk/study note: pure userspace ABI; renumbering is impossible without breaking compatibility.
