# Research: sources/bpf-next/arch/alpha/include/uapi/asm/termios.h

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/termios.h`
- Purpose: carries older tty compatibility structs (`sgttyb`, `tchars`, `ltchars`, `winsize`, `termio`) and the legacy `termio` control-character indices.
- Dependencies/integration/risk/study notes: depends on `asm/ioctls.h` and `asm/termbits.h`. Main risk is compatibility ambiguity: `_VEOF/_VMIN` and `_VEOL/_VTIME` intentionally share indices depending on canonical mode.
