# Research: sources/bpf-next/include/dt-bindings/reset/ti-syscon.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/ti-syscon.h`
Flag definitions for TI syscon-based reset controllers rather than per-reset IDs. Important symbols encode capability and polarity (`ASSERT_NONE`, `DEASSERT_SET`, `STATUS_CLEAR`), letting drivers describe whether assert/deassert/status semantics are implemented and whether they are active-high vs active-low. Study note: these are bit flags for reset metadata, not reset line numbers.
