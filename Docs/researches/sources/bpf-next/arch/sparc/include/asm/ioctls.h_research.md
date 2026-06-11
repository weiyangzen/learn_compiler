# Research: sources/bpf-next/arch/sparc/include/asm/ioctls.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/ioctls.h`
- Purpose: arch wrapper for uapi ioctl numbers with legacy aliasing.
- Key symbols/config: includes `<uapi/asm/ioctls.h>` and redefines `TIOCGETC`, `TIOCGETP`, `TIOCGLTC`, `TIOCSLTC`, `TIOCSETP`, `TIOCSETN`, `TIOCSETC` to internal `__*` names.
- Dependencies/integration: tty/ioctl users get the SPARC UAPI plus historical names.
- Risks/study notes: tiny compatibility header; the only meaningful behavior is preserving old ioctl spellings.
