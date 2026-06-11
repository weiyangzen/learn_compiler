# Research: sources/bpf-next/drivers/tty/tty_ldsem.c

Source group: `group-003392-35a0c1a9993b`
Grouped report: `Docs/researches/groups/group-003392-35a0c1a9993b_research.md`

## `sources/bpf-next/drivers/tty/tty_ldsem.c`
- Implements the custom ldisc semaphore: rwsem-like behavior with timeout support, writer priority, and no downgrade path.
- Important symbols: `struct ld_semaphore`, count bias encoding (`LDSEM_*`), reader/writer waiter lists, `ldsem_down_read()/down_write()`, trylock variants, and timeout handlers `down_read_failed()`/`down_write_failed()`. `tty_ldisc.c` relies on this for safe ldisc transitions.
- Risks/study notes: the algorithm is subtle atomic-state machinery, not a thin wrapper over standard rwsems. Timeout cleanup and reader wakeup after writer timeout are the easiest places to introduce regressions.
