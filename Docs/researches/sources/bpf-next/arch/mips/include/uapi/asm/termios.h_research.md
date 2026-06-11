# Research: sources/bpf-next/arch/mips/include/uapi/asm/termios.h

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/termios.h`
- Purpose: higher-level MIPS tty UAPI structures and modem-line constants.
- Important symbols: `sgttyb`, `tchars`, `ltchars`, `winsize`, `termio`, `TIOCM_*`.
- Dependencies/integration: includes `asm/termbits.h` and `asm/ioctls.h`; supports legacy tty interfaces alongside termios.
- Risks/study notes: comment notes `sg_flags` is SGI-specific `int`, not `short`; `termio.c_cc` uses `NCCS` rather than `NCC`, which is unusual and worth verifying when studying compat paths.
