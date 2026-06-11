# Research: sources/bpf-next/lib/bust_spinlocks.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/bust_spinlocks.c`
- Purpose: minimal generic `bust_spinlocks()` for oops/panic paths.
- Important symbols: `bust_spinlocks(int yes)` increments/decrements `oops_in_progress`, unblanks console, and wakes `klogd` when the last nested oops finishes.
- Dependencies/config: uses console/tty/printk globals.
- Integration role: fallback arch support ensuring crash diagnostics can reach consoles despite normal lock discipline.
- Risks: deliberately breaks normal locking assumptions; only suitable for fatal/error paths.
- Study notes: tiny but important crash-path hook.
