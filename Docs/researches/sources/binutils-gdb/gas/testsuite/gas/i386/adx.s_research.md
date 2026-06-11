# Research: sources/binutils-gdb/gas/testsuite/gas/i386/adx.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/adx.s`
ADX coverage for `adcx`/`adox`, their `l` suffixed aliases, multiple memory forms, both syntaxes, and a repeated `.code16` Intel block. Dependencies are only arch support implied by the mnemonics; the main risk is operand-order and mode-specific encoding drift between AT&T and Intel parsers.
