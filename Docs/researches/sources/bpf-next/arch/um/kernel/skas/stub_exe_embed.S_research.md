# Research: sources/bpf-next/arch/um/kernel/skas/stub_exe_embed.S

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/skas/stub_exe_embed.S`
Purpose: embed the built `arch/um/kernel/skas/stub_exe` binary into the UML kernel image. Important symbols: `stub_exe_start`, `stub_exe_end`, `.incbin`, `__INITDATA`. Dependencies: generated `stub_exe` artifact from the Makefile and linker macros from `<linux/linkage.h>`. Integration role: gives `os-Linux/skas/process.c` direct access to the helper ELF bytes for memfd/tmpfile creation. Risks/study notes: embed path is build-system-sensitive; if the stub build fails or layout changes, runtime userspace launch breaks.
