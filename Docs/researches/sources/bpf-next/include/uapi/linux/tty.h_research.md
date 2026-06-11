# Research: sources/bpf-next/include/uapi/linux/tty.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/tty.h`
Defines numeric line-discipline IDs for TTY subsystems. `N_TTY` through `N_CAN327` and `NR_LDISCS` are the visible ABI used in `TIOCSETD`/`TIOCGETD` style configuration elsewhere. There are no struct dependencies; integration is with serial/network-over-tty stacks. Risk is primarily semantic: the numbers are stable ABI, and `NR_LDISCS` must track the newest discipline plus one.
