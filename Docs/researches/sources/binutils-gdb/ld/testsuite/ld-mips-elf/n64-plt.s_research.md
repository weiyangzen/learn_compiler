# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/n64-plt.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/n64-plt.s`
PIC0 caller defining `foo` that does `j bar`; meant to trigger N64 PLT/call relocation handling against the library object. Key config: `.abicalls`, `.option pic0`. Study direct jump-to-external behavior under PIC-disabled codegen.
