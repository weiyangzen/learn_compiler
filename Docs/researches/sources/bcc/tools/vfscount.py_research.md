# Research: sources/bcc/tools/vfscount.py

Source group: `group-000083-feb68c6be9ae`
Grouped report: `Docs/researches/groups/group-000083-feb68c6be9ae_research.md`

## `sources/bcc/tools/vfscount.py`
Purpose: count calls to all `vfs_*` kernel functions and print totals by instruction pointer/symbol. Important symbols: `counts` hash keyed only by `PT_REGS_IP(ctx)` and a single `do_count` kprobe handler attached with regex `^vfs_.*`. Dependencies/integration: BCC regex kprobe attachment and `b.ksym()` for post-run symbolization; runtime model is sleep-until-interrupt, then dump sorted counts. Risks/study notes: IP-based grouping avoids embedding names in BPF but assumes stable kprobe IP-to-symbol mapping; regex attachment can be broad and expensive on kernels with many `vfs_*` symbols.
