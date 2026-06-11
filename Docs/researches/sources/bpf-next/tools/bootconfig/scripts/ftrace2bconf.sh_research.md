# Research: sources/bpf-next/tools/bootconfig/scripts/ftrace2bconf.sh

Source group: `group-004415-670c3ad71113`
Grouped report: `Docs/researches/groups/group-004415-670c3ad71113_research.md`

## `sources/bpf-next/tools/bootconfig/scripts/ftrace2bconf.sh`
- Purpose: reverse-translates current live ftrace configuration into bootconfig syntax.
- Important symbols/functions: `emit_kv()` prints flattened bootconfig assignments; `global_options()`, `instance_options()`, and `event_options()` read tracefs state and emit corresponding keys; unresolved histogram dependencies are retried through `UNRESOLVED_EVENTS` because hist triggers may reference variables defined elsewhere.
- Dependencies: mounted `tracefs`/`debugfs`, current kernel tracing files, and text parsing through `cat`, `grep`, `sed`, `ls`.
- Integration role: round-trip companion to `bconf2ftrace.sh`, enabling extraction of a boot-time config from an already tuned runtime tracing session.
- Risks/study notes: some state cannot round-trip faithfully, and the script explicitly warns about lost wildcard expressions for graph/ftrace filters; it retries unresolved histogram variable ordering only three times, so cyclic or more complex dependencies still fail.
