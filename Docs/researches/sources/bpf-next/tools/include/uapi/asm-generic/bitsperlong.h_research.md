# Research: sources/bpf-next/tools/include/uapi/asm-generic/bitsperlong.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/uapi/asm-generic/bitsperlong.h`
- Purpose: userspace-visible definition of `__BITS_PER_LONG` and `__BITS_PER_LONG_LONG`.
- Important symbols: `__BITS_PER_LONG`, `__BITS_PER_LONG_LONG`.
- Dependencies: compiler predefined macros `__CHAR_BIT__`, `__SIZEOF_LONG__`.
- Integration role: foundational size/config input for many UAPI headers and syscall-selection macros.
- Risks/study notes: fallback defaults `__BITS_PER_LONG` to `32` if compiler support is insufficient; wrong arch overrides would cascade into ABI bugs.
