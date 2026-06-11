# Research: sources/bcc/tools/swapin.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/swapin.py`
- Purpose: counts swap-in events by process and prints interval snapshots.
- Important symbols: `counts` hash keyed by `{pid,comm}`; `trace_swap_read()` increments on each `swap_readpage` or `swap_read_folio`.
- Dependencies/config: BCC kprobe attachment falls back between `swap_readpage` and `swap_read_folio`; batch-delete support is used if available.
- Integration role: very small process-level VM pressure counter.
- Risks/study notes: the BPF source is passed inline to `BPF(text=...)`, but the debug/`--ebpf` path tries to print `bpf_text`, which is undefined and would raise `NameError`; no filtering options beyond interval/count.
