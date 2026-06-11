# Research: sources/bcc/tests/python/test_trace2.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_trace2.py`
- Purpose: Python harness for a similar pointer-keyed scheduler probe, but with a leaf containing padding plus `__int128`.
- Important symbols/configuration: inline `text` defines `struct Counters { char unused; __int128 stat1; }`; attaches to `finish_task_switch`; prints the two 64-bit halves of `stat1`.
- Dependencies: `bcc.BPF`, `time.sleep`.
- Integration role: tests compilation and Python decoding of 128-bit fields in map values under real probe traffic.
- Risks: no assertions beyond successful iteration/print; mainly a smoke test. `b` is not kept on `self`, relying on attached probes/table references staying alive.
- Study notes: useful for seeing how BCC exposes `__int128` as a two-element sequence in Python.
