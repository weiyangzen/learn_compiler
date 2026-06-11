# Research: sources/bpf-next/init/noinitramfs.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/init/noinitramfs.c`
- Purpose: fallback rootfs population path when no initramfs is used.
- Important symbols: `default_rootfs()` creates minimal `/dev`, `/dev/console`, and `/root`, then enables usermode helpers; registered with `rootfs_initcall`.
- Integration: complements `initramfs.c`; provides just enough filesystem state for early init to run.
- Risks/study notes: intentionally tiny; failure only logs a warning and returns the initcall error.
