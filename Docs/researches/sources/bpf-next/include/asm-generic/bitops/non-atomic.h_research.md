# Research: sources/bpf-next/include/asm-generic/bitops/non-atomic.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/bitops/non-atomic.h`
- Purpose: binds generic non-atomic helpers to `arch_*` names, then exposes the public non-instrumented or instrumented interface.
- Key symbols: macro aliases from `arch___set_bit` to `generic___set_bit`, etc.; includes `non-instrumented-non-atomic.h`.
- Dependencies/integration: bridge layer between raw generic implementations and higher-level bitops API naming.
- Risks/study notes: behavior is almost entirely by aliasing; if another arch header overrides these before inclusion, semantics change.
