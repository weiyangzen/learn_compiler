# Research: sources/bpf-next/arch/powerpc/math-emu/stfd.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/stfd.c`
Stores an emulated FP register image to user memory as an 8-byte double via `copy_to_user`. It intentionally does almost nothing else. Risk is limited to user-copy failure.
