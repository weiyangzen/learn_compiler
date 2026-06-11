# Research: sources/bcc/tools/old/compactsnoop.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/compactsnoop.py`
Purpose: traces memory compaction latency and optionally memory-watermark context plus kernel stack. Important symbols: compile-time toggles `EXTNEDED_FIELDS`/`NO_EXTENDED`, maps `start`, `stack_traces`, perf `events`, probes around `compact_zone`, `compaction_suitable`, and `fragmentation_index`; user helpers `zone_idx_to_str()` and `compact_result_to_str()`. Dependencies/integration: hard-codes enough MM structs to read compaction fields; runtime checks `platform.machine() == 'x86_64'`; uses perf-buffer event structs for richer output. Risks/study notes: the macro name is misspelled as `EXTNEDED_FIELDS` consistently, so it works internally but is easy to mishandle later; zone index decoding is explicitly x86_64-specific; stack capture uses `BPF_F_REUSE_STACKID`, so collisions/reuse behavior matters when studying hot paths.
