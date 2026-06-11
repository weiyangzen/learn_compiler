# Research: sources/bcc/tools/dbslower.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/dbslower.py`
Purpose: trace slow MySQL/PostgreSQL queries over a threshold using either USDT probes or MySQL uprobes/uretprobes.
Important symbols/config: `temp` stores start timestamp and query source; `data_t` emits `pid,timestamp,duration,query`; mode macros `USDT/MYSQL56/MYSQL57/THRESHOLD` are text-injected based on CLI and symbol inspection.
Dependencies/integration: PostgreSQL path is USDT-only; MySQL uprobe mode inspects exported `dispatch_command` symbols via BCC helpers; autodiscovery uses `pidof`.
Risks/study notes: uprobes are MySQL-version-specific and infer calling convention from symbol names; query text is truncated to 256 bytes; autodiscovery and USDT availability can fail silently outside expected packaging/builds.
