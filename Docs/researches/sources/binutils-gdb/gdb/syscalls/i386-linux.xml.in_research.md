# Research: sources/binutils-gdb/gdb/syscalls/i386-linux.xml.in

Source group: `group-000362-f685b737a6ae`
Grouped report: `Docs/researches/groups/group-000362-f685b737a6ae_research.md`

## `sources/binutils-gdb/gdb/syscalls/i386-linux.xml.in`
Template/input version of the i386 Linux table. It carries the same syscall names and numbers as the generated `.xml`, but omits `groups`, making it the architecture-specific numbering source rather than the final enriched artifact. It depends on the same kernel syscall table comment source and `gdb-syscalls.dtd`; visible syntax uses `<!DOCTYPE feature ...>` instead of the generated file’s `<!DOCTYPE syscalls_info ...>`. Integration role appears to be “authoritative raw list” for generation or post-processing. Risk: any manual edit that changes numbering here without matching regeneration logic or default-group overlays will desynchronize the produced `.xml`.
