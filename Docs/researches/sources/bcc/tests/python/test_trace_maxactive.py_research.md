# Research: sources/bcc/tests/python/test_trace_maxactive.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_trace_maxactive.py`
- Purpose: verifies `maxactive` parameter plumbing for kretprobes.
- Important symbols/configuration: same small `stats` map pattern as `test_trace4.py`; `attach_kretprobe(..., maxactive=128)`.
- Dependencies: `bcc.BPF`.
- Integration role: specifically covers a kretprobe configuration knob that matters for concurrent function instances.
- Risks: only checks that attachment works and events fire; it does not validate saturation behavior around `maxactive`.
- Study notes: this is essentially a configuration smoke test.
