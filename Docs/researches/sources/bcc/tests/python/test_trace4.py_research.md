# Research: sources/bcc/tests/python/test_trace4.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_trace4.py`
- Purpose: tests regex-based kprobe and kretprobe attachment behavior.
- Important symbols/configuration: map `stats`; `hello` and `goodbye`; regex built from `self.b.get_syscall_prefix() + b"bp.*"`; second test attaches to `^tcp_enter_cwr.*` to check name escaping/period handling.
- Dependencies: `bcc.BPF`.
- Integration role: validates regex probe expansion and that return probes can coexist with entry probes on multiple matched symbols.
- Risks: assertion thresholds depend on how many `bpf`-prefixed syscalls/probes fire during setup. Not a deep semantic test.
- Study notes: useful when studying how BCC normalizes syscall prefixes across architectures.
