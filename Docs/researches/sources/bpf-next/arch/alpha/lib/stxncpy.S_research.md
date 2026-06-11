# Research: sources/bpf-next/arch/alpha/lib/stxncpy.S

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/alpha/lib/stxncpy.S`
Internal Alpha assembly helper for bounded string copy used by `strncpy`, `stpncpy`, and `strncat`, with nonstandard calling/return conventions to share work across those APIs. Key symbols are `stxncpy_aligned` and `__stxncpy`; the code splits co-aligned vs unaligned source/destination paths, tracks end-of-count via `t10`, last byte written via `t12`, and uses Alpha byte-mask/extract ops (`mskq*`, `extq*`, `zap*`, `cmpbge`) to detect NUL and avoid over-reading. Integration role is low-level libc/kernel string primitive support on Alpha; main risks are alignment-sensitive control flow, SEGV avoidance in unaligned startup, and heavy ABI coupling to callers that expect the documented register side effects.
