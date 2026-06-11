# Research: sources/bpf-next/arch/parisc/kernel/syscalls/Makefile

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/syscalls/Makefile`
- Purpose/integration: Kbuild glue that generates PA-RISC syscall number headers and syscall table include files from `syscall.tbl`.
- Key symbols/deps/risks/study notes: emits `unistd_32.h`, `unistd_64.h`, `syscall_table_32.h`, and `syscall_table_64.h` using `scripts/syscallhdr.sh` and `scripts/syscalltbl.sh`. This file is straightforward; the main study point is that assembly in `syscall.S` consumes the generated table headers, so table generation is part of the syscall ABI pipeline.
