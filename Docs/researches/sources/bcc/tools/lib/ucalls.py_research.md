# Research: sources/bcc/tools/lib/ucalls.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/lib/ucalls.py`
- Purpose: summarizes high-level language method calls and optionally syscalls, with either counts or total latency per method/syscall.
- Important symbols/config: language-specific USDT wiring sets `entry_probe`, `return_probe`, and argument-reading snippets; BPF maps switch between count mode (`counts`, `syscounts`) and latency mode (`times`, `entry`, `systimes`, `sysentry`) via `#define` templating.
- Dependencies/integration: supports Java/Perl/PHP/Python/Ruby/Tcl USDT plus raw syscall tracepoints; shell wrappers like `javacalls.sh` front this file.
- Risks/study notes: latency correlation for language calls assumes entry and return probes expose identical method/class arguments; recursive calls are explicitly not handled except by exact `(pid, method)` map key semantics, so same-method recursion can overwrite timestamps.
