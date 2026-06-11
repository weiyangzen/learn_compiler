# Research: sources/binutils-gdb/gdb/mips-linux-tdep.h

Source group: `group-000331-9266fdea9766`
Grouped report: `Docs/researches/groups/group-000331-9266fdea9766_research.md`

## `sources/binutils-gdb/gdb/mips-linux-tdep.h`
- Purpose: shared Linux/MIPS ABI constants, typedefs, register-slot numbering, target-description externs, and prototypes for regset conversion helpers.
- Important symbols: `ELF_NGREG`/`ELF_NFPREG`, `mips_elf_*` and `mips64_elf_*` types model kernel ELF regsets; `FPR_BASE`, `PC`, `CAUSE`, `BADVADDR`, `DSP_CONTROL`, `EF_*`, and `MIPS64_EF_*` define ptrace/core indices; `MIPS_RESTART_REGNUM = 79` reserves the Linux syscall-restart pseudo-register slot.
- Integration role: consumed by both `mips-linux-tdep.c` and `mips-linux-nat.c` so live ptrace access and core-file decoding share the same numbering and structure sizes.
- Dependencies: target-description support via `gdbsupport/tdesc.h`; actual semantics depend on the implementation file and kernel ABI compatibility.
- Risks: comments say values are copied from kernel headers; if kernel-side definitions drift, both ptrace and core handling can silently diverge.
- Study notes: this header is the quickest map from GDB regnums to Linux/MIPS external ABI slots.
