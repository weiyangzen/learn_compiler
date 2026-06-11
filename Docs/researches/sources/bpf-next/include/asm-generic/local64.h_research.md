# Research: sources/bpf-next/include/asm-generic/local64.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/local64.h`
- Purpose: `local64_t` API with either `local_t` reuse on 64-bit or `atomic64_t` on 32-bit.
- Key symbols/config: dual definition paths on `BITS_PER_LONG == 64`; full `local64_*` API plus non-atomic `__local64_*`.
- Dependencies/integration: extends `local_t` semantics to 64-bit counters.
- Risks/study notes: ABI/performance differ between 32-bit and 64-bit builds; the 64-bit path wraps `local_t`, so arch-specific `local_t` optimizations would propagate here.
