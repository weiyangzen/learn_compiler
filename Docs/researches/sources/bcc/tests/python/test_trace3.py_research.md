# Research: sources/bcc/tests/python/test_trace3.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_trace3.py`
- Purpose: runtime harness for `test_trace3.c`, generating real block I/O with `dd` and checking map iteration consistency.
- Important symbols/configuration: loads source file from argv; conditionally attaches `blk_start_request`; always attaches `blk_mq_start_request` and `blk_update_request`; checks `len(list(keys)) == len(map)`.
- Dependencies: `bcc.BPF`, `subprocess`, file writes to `/opt/trace3.txt`.
- Integration role: end-to-end validation of block request start/completion tracing and histogram map usability from Python.
- Risks: assumes writable `/opt` hitting real disk rather than tmpfs. Uses live kernel block symbols, so portability is limited.
- Study notes: the conditional `BPF.get_kprobe_functions(b"blk_start_request")` pattern mirrors common tool fallback logic.
