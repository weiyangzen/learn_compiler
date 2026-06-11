# Research: sources/bcc/tools/funccount.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/funccount.py`
- Purpose: generic counter for kernel functions, user-space functions, tracepoints, and USDT probes; dynamically generates one BPF handler per matched probe and aggregates counts in `BPF_ARRAY(counts)`.
- Important symbols/config: `Probe` parses `p/t/u` patterns, resolves libraries with `BPF.find_library/find_exe`, enforces `BPF.get_probe_limit()`, and rewrites wildcard patterns to anchored regex unless `-r` is used; `Tool` handles interval/duration/timestamp/debug/CPU/PID filtering.
- Dependencies/integration: heavy use of BCC probe discovery APIs (`get_kprobe_functions`, `get_user_functions_and_addresses`, `get_tracepoints`, `USDT.enumerate_probes`); attach path differs by probe type, and USDT attachment is preconfigured during `load()`.
- Risks/study notes: uprobe dedup is address-based and function-name-based to avoid duplicate addresses, so some aliases are intentionally dropped; CPU/PID filters are baked into generated C; empty match set is fatal; counts are cleared between intervals except on exit.
