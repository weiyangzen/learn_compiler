# Research: sources/bpf-next/arch/um/os-Linux/umid.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/umid.c`
Purpose: host-side implementation of UML machine identity and per-instance directory management. Important symbols: `set_umid()`, `make_umid()`, `umid_file_name()`, `create_pid_file()`, `remove_umid_dir()`, `set_uml_dir()`, globals `umid`, `uml_dir`. Dependencies: filesystem operations, `$HOME`, process liveness via `kill(pid, 0)`, and early/exit initcall hooks. Integration role: creates `~/.uml/...` (or configured path) storage for pid files and other instance-unique artifacts, enabling multiple UML instances to coexist. Risks/study notes: there are acknowledged races between stale-dir cleanup and concurrent instance startup/shutdown; fallback to random UMID after failure is intentionally forgiving.
