# Research: sources/bpf-next/include/uapi/asm-generic/bitsperlong.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/bitsperlong.h`
- Purpose: exposes user-visible `__BITS_PER_LONG` and `__BITS_PER_LONG_LONG`.
- Important symbols/config: prefers compiler macros `__CHAR_BIT__` and `__SIZEOF_LONG__`; otherwise defaults `__BITS_PER_LONG` to 32 and documents why 64-bit-capable architectures should override if necessary.
- Dependencies/integration: foundational ABI header included by many asm-generic type definitions.
- Risks/study notes: this header is sensitive for mixed 32/64-bit user ABI; the fallback path is intentionally conservative.
