# Research: sources/bpf-next/arch/sparc/kernel/termios.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/termios.c`
- Purpose: converts between kernel `ktermios` and user-visible legacy `termio`, `termios`, and `termios2` layouts for SPARC.
- Important symbols: `_VMIN`, `_VTIME`, `kernel_termios_to_user_termio()`, `user_termios_to_kernel_termios()`, `kernel_termios_to_user_termios()`, `_1` legacy variants.
- Dependencies: `linux/termios_internal.h`, usercopy helpers, and the canonical `ICANON`/`VMIN`/`VTIME` semantics.
- Integration role: architecture-specific ABI marshalling for tty ioctls touching historical terminal structures.
- Risks/study: non-canonical mode remaps `c_cc[4:5]` from `VEOF/VEOL` to `VMIN/VTIME`; this is pure userspace ABI compatibility logic.
