# Research: sources/bcc/tools/dcsnoop.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/dcsnoop.py`
Purpose: trace dcache lookups, defaulting to misses and optionally including fast-path references.
Important symbols/config: `entrybypid` stores lookup name by TID on `d_lookup` entry; `kretprobe__d_lookup` reports misses when return is null; optional `trace_fast` hooks `lookup_fast` and emits type `LOOKUP_REFERENCE`.
Dependencies/integration: depends on VFS internal functions `d_lookup` and `lookup_fast`; user space prints elapsed wall time since startup.
Risks/study notes: tightly coupled to kernel namei internals and function signatures; filename capture is basename only; “all lookups” mode mixes fast references and slow-path misses, not a full lookup taxonomy.
