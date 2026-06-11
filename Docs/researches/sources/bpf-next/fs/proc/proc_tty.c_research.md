# Research: sources/bpf-next/fs/proc/proc_tty.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/proc_tty.c`
- Purpose: builds `/proc/tty` subtree and per-driver proc entries, plus `/proc/tty/drivers` and `/proc/tty/ldiscs`.
- Important symbols/config: `show_tty_range()`, `show_tty_driver()`, seq ops over `tty_drivers`, `proc_tty_register_driver()`, `proc_tty_unregister_driver()`, `proc_tty_init()`.
- Dependencies/integration: depends on global tty driver list, `tty_mutex`, driver `ops->proc_show`, and procfs mkdir/create helpers.
- Risks/study notes: `/proc/tty/driver` directory is intentionally mode-restricted to user-read/execute only; the comment calls out serial timing side-channel risk. Driver-specific proc entries are created only if the driver supplies `proc_show`.
