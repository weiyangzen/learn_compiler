# Research: sources/bpf-next/tools/testing/selftests/arm64/bti/assembler.h

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/bti/assembler.h`
Purpose: common assembler macros for BTI tests. Important symbols are function/size helpers, GNU property note emission via `emit_aarch64_feature_1_and`, and macros for `paciasp`, `autiasp`, and the various `bti` landing-pad hints. Integration role: centralizes ELF note emission and architectural hint encodings for all BTI assembly sources. Study note: the note contents depend on compile-time `BTI`, making the same source able to emit BTI or non-BTI properties.
