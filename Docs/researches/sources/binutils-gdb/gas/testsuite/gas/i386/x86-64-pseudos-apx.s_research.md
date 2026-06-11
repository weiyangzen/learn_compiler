# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-pseudos-apx.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-pseudos-apx.s`
Purpose: APX-focused pseudo-prefix coverage. Important items: `{load}`/`{store}` with APX REX2, EVEX-promoted legacy forms, three-operand NDD integer forms, extended regs up to `%r31`, and new mnemonics like `ccmpb/cfcmovb/ctestb`. Integration role: APX parser/encoder plus pseudo-prefix semantics. Risks/study notes: dense and forward-looking; understand it in layers: REX2 access, EVEX promotion, NDD ternaries, then APX “new” instructions.
