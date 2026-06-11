# Research: sources/bpftrace/tests/attached_probe.cpp

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/attached_probe.cpp`
- Purpose: minimal regression test for `AttachedProbe::make()` rejecting an invalid kprobe definition.
- Key symbols: constructs `Probe` with `ProbeType::kprobe`, empty `attach_point`, and zero `address`, then expects `AttachedProbe::make()` to fail.
- Integration/risk/study notes: validates attach-time input sanity before kernel interaction. Coverage is intentionally tiny; if probe validation rules expand, this file will not catch much beyond the empty-name/zero-address case.
