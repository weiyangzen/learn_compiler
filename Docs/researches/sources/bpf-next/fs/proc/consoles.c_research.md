# Research: sources/bpf-next/fs/proc/consoles.c

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/proc/consoles.c`
- Purpose: seqfile implementation of `/proc/consoles`, listing registered kernel consoles with flags and optional tty device numbers.
- Important symbols: `show_console_dev()`, seq ops `c_start/c_next/c_stop`, `proc_consoles_init()`.
- Dependencies: console list traversal, `console_lock()` for `con->device()` serialization, tty driver major/minor mapping.
- Integration role: exposes console registration state to userspace in a compact textual format.
- Risks: locking is the interesting part: traversal uses `console_list_lock()`, but device lookup still takes `console_lock()` because console state can change concurrently.
- Study notes: the output encodes readability/writability/unblank support plus a small flag legend (`E`, `C`, `B`, `N`, etc.); useful example of proc seq iteration over an hlist.
