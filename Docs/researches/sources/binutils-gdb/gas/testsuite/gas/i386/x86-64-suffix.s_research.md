# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-suffix.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-suffix.s`
Checks disassembly/assembly suffix behavior for instructions whose width is easy to lose, such as `iret{w,l,q}`, `sysret{l,q}`, `monitor`, `mwait`, VMX leaf opcodes, and `adcx/adox` width-specific spellings. It toggles AT&T and Intel syntax and uses a normal `mov %rsp,%rbp` / `mov rbp,rsp` to ensure surrounding width context does not interfere; integration is with `-Msuffix` disassembly expectations and parser suffix preservation. Risk: these are highly mnemonic-sensitive tests, so alias normalization changes can cause noisy regressions.
