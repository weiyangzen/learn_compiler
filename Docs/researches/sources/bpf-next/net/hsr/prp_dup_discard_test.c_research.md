# Research: sources/bpf-next/net/hsr/prp_dup_discard_test.c

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/hsr/prp_dup_discard_test.c`
KUnit coverage for PRP duplicate-discard sequence tracking. It builds minimal `hsr_node`/`hsr_frame_info` test fixtures, then exercises `prp_register_frame_out()` across forward, duplicate, timeout, out-of-sequence, and late-LAN-B cases, with helper assertions inspecting the sequence-block xarray. Dependencies are HSR framing internals and KUnit, so this is tightly coupled to the sequence-block implementation rather than black-box behavior. Study note: these tests document intended duplicate-discard semantics better than comments do; risk is that they assume internal data structure layout and timing constants directly.
