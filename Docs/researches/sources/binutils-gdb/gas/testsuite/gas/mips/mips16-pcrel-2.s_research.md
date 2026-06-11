# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-2.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-2.s`
Same boundary matrix as `mips16-pcrel-0.s`, but with `.set noreorder` and `.set nomacro`. This isolates raw assembler behavior without scheduling or macro side effects; if results differ from `-0`, the bug is likely in reordering or macro expansion rather than relocation logic itself.
