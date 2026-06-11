# Research: sources/binutils-gdb/gprofng/src/PreviewExp.cc

Source group: `group-000471-429faed3b5de`
Grouped report: `Docs/researches/groups/group-000471-429faed3b5de_research.md`

## `sources/binutils-gdb/gprofng/src/PreviewExp.cc`
- Purpose: implements a lightweight `Experiment` subclass used to preview experiment metadata without fully processing packet data.
- Important symbols:
  - `experiment_open` resolves experiment/group directory, reads log and notes, and marks resumed incomplete experiments by zeroing `last_event`.
  - `preview_info` returns a label/value vector describing experiment/group status, header/comments, errors, warnings, and notes.
  - `mqueue_str` renders an `Emsgqueue` via `pr_mesgs` and trims the final newline.
- Dependencies: inherits from `Experiment`; uses `DbeSession`, `Emsg`, and `Print.cc` helper `pr_mesgs`.
- Integration role: likely backs quick preview UI/report flows where full event decoding would be too expensive.
- Risks:
  - Return values are heap-allocated strings collected in `Vector<char*>`; ownership is external and easy to leak.
  - Group failure handling relies on filename suffix `.erg` when directory resolution fails.
- Study notes:
  - `PreviewExp` explicitly acknowledges it does not process all packets, so timing fields can be intentionally incomplete.
