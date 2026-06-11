# Research: sources/bpf-next/tools/testing/selftests/arm64/bti/btitest.h

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/bti/btitest.h`
Purpose: declarations for BTI trampolines and stub functions. Important symbols are `call_using_br_x0()`, `call_using_br_x16()`, `call_using_blr()`, and the landing-pad test targets (`nohint_func`, `bti_*_func`, `paciasp_func`). Integration role: shared contract between the C test driver and assembly implementations. Study note: the function set is chosen to exercise different valid and invalid branch target types.
