# Research: sources/bpf-next/tools/include/asm-generic/bitops/fls.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/asm-generic/bitops/fls.h`
- Implements `generic_fls(unsigned int)` and maps `fls()` to it if the architecture does not override. It returns 0 for input 0 and otherwise a 1-based position of the most significant set bit.
- Integration role: used by generic bitops and by `fls64()` on 32-bit builds.
- Study note: unlike `__fls`, this one defines behavior for zero.
