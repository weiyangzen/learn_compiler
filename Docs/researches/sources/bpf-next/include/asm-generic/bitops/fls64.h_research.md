# Research: sources/bpf-next/include/asm-generic/bitops/fls64.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/bitops/fls64.h`
- Purpose: 64-bit `fls64()` wrapper that adapts to 32-bit or 64-bit `long` ABIs.
- Key symbols/config: `BITS_PER_LONG` selects either split-high-word logic (`fls(h)+32`) or `__fls(x)+1`; compile-time `#error` for unsupported word sizes.
- Dependencies/integration: depends on `asm/types.h`, `fls()`, and `__fls()` from lower-level bitops headers.
- Risks/study notes: behavior differs by ABI path, so correct `BITS_PER_LONG` setup is critical; zero is handled explicitly only on 64-bit path.
