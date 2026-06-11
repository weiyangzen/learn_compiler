# Research: sources/bpf-next/include/uapi/asm-generic/termbits.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/asm-generic/termbits.h`
Purpose: main generic termios structure definitions and expanded tty flag/baud constants.

- Important symbols/config: `tcflag_t`; `NCCS=19`; `struct termios`, `termios2`, `ktermios`; control-character indices `VINTR..VEOL2`; extra flag bits like `IXON`, `IUTF8`, `ONLCR`; baud/mode masks `CBAUD`, `CSIZE`, `BOTHER`, extended baud values up to `B4000000`; local flags `ISIG`, `ICANON`, `ECHO`, `EXTPROC`; `TCSANOW..TCSAFLUSH`.
- Dependencies: `asm-generic/termbits-common.h`.
- Integration role: tty configuration ABI for `tcgetattr`/`tcsetattr`-style interfaces and ioctl structs.
- Risks: `termios`, `termios2`, and `ktermios` are similar but not interchangeable; incorrect use of `BOTHER`/extended baud masks can misencode speeds.
- Study notes: `termios2`/`ktermios` add explicit `c_ispeed` and `c_ospeed`, unlike classic `termios`.
