# Research: sources/bpf-next/tools/testing/selftests/arm64/bti/teststubs.S

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/bti/teststubs.S`
Purpose: assembly functions with different landing-pad encodings for BTI validation. Important symbols are `bti_none_func`, `bti_c_func`, `bti_j_func`, `bti_jc_func`, `paciasp_func`, and `nohint_func`. Integration role: target functions whose entry instructions determine whether each trampoline should fault. Study note: `paciasp_func` is included because PACIASP can act as a valid call landing pad in BTI contexts.
