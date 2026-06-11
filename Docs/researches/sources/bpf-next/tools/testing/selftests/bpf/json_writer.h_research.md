# Research: sources/bpf-next/tools/testing/selftests/bpf/json_writer.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/json_writer.h`
- Purpose: public API for the JSON streaming writer.
- Important symbols: `json_writer_t`, constructor/destructor, pretty/reset, name/value emitters, typed field helpers, object/array boundaries.
- Dependencies/integration: paired with `json_writer.c`.
- Risks/study notes: declares `jsonw_float()` even though the implementation hides it under `#ifdef notused`; callers should stick to `jsonw_float_fmt()` if portability matters within this tree.
