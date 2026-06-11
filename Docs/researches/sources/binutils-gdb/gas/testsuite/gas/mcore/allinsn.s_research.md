# Research: sources/binutils-gdb/gas/testsuite/gas/mcore/allinsn.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mcore/allinsn.s`
Broad MCore instruction corpus generated through macro `test insn text=""`, exporting one label per opcode and covering arithmetic, branches, loads/stores, control registers, literals, comment styles, register aliases (`sp` for `r0`), and mixed-case mnemonics. It depends on the MCore backend’s full parser and encoder tables plus pseudo-ops like `.literals`. Risk is low readability on failure, but it is the visible “all instructions” smoke matrix for the target.
