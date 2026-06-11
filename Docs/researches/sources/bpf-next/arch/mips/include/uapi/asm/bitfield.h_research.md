# Research: sources/bpf-next/arch/mips/include/uapi/asm/bitfield.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/bitfield.h`
- Endianness-dependent helper macro for laying out C bitfields in MIPS UAPI structs.
- `__BITFIELD_FIELD(field, more)` reverses member order based on `__MIPSEB__` vs `__MIPSEL__`.
- Risk/study note: many instruction/register layout structs depend on this; wrong endianness selection would corrupt binary decoding.
