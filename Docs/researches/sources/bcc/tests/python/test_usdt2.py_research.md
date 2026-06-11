# Research: sources/bcc/tests/python/test_usdt2.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_usdt2.py`
- Purpose: tests multiple USDT contexts from different PIDs and BPF-side PID filtering.
- Important symbols/configuration: three app instances emit different integer values; two `USDT` contexts enable different subsets of probes; `FILTER` placeholder becomes `pid == self.app.pid`.
- Dependencies: `bcc.BPF`, `USDT`, `gcc`, `ctypes`, temp executable.
- Integration role: verifies that multiple USDT contexts can be compiled together and that events from specific traced PIDs/probes land in the intended perf outputs.
- Risks: comments and assertions reflect that some events should remain absent; understanding expected zeros is important. Third process is intentionally untraced.
- Study notes: useful example of composing several USDT contexts into one BPF program.
