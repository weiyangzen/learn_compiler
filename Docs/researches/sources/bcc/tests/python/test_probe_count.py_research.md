# Research: sources/bcc/tests/python/test_probe_count.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_probe_count.py`
- Purpose: validates probe accounting, regex attachment counting, auto-attached probe naming, quota failures, and nonexistent-symbol failures.
- Important symbols/configuration: `BPF.num_open_kprobes()`, global `_get_num_open_probes()`, `TRACEFS/available_filter_functions`, automatic `kprobe__schedule` / `kretprobe__schedule`.
- Dependencies: `bcc.BPF`, `TRACEFS`, filesystem access under tracefs.
- Integration role: tests BCC bookkeeping around attach/detach, not BPF program logic itself.
- Risks: counts depend on current kernel symbol inventory and tracefs contents. Regex attachments to `.*` intentionally exceed quotas and raise.
- Study notes: good reference for distinguishing per-instance probe counts from process-global open-probe tracking.
