# Research: sources/binutils-gdb/sim/igen/filter.h

Source group: `group-000616-24de944a634b`
Grouped report: `Docs/researches/groups/group-000616-24de944a634b_research.md`

## `sources/binutils-gdb/sim/igen/filter.h`
- Purpose: public interface for the IGEN filter set utility.
- Important symbols/config: declares opaque `filter`, parsing/merge/query helpers, `is_filtered_out`, `filter_next`, and `dump_filter`.
- Dependencies: `lf.h` for debug dumping.
- Integration role: used by generator subsystems to reason about field-name/tag sets without exposing list internals.
- Risks: comments say “strict subset” but implementation in `filter_is_subset` accepts equality; callers need to trust code, not wording.
- Study notes: the API assumes empty filter equals `NULL`, which simplifies callers but makes ownership/lifetime invisible.
