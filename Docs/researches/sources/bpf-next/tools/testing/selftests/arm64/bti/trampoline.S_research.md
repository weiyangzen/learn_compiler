# Research: sources/bpf-next/tools/testing/selftests/arm64/bti/trampoline.S

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/bti/trampoline.S`
Purpose: assembly trampolines that transfer control using `br x0`, `br x16`, or `blr x0`. Important symbols are `call_using_br_x0`, `call_using_br_x16`, and `call_using_blr`, with BTI/PAC decoration on the trampoline entries. Integration role: generates the distinct branch types needed to test BTI landing-pad classification. Study note: `call_using_blr` saves/restores frame/link state because it behaves like a call rather than a jump.
