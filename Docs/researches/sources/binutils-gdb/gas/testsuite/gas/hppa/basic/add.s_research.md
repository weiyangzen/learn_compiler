# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/add.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/add.s`
PA-RISC 1.1 syntax enumerator for register `add` families (`add/addl/addo/addc/addco`) and their completers (`l`, `tsv`, `c`) across the condition-code suffix space. Dependencies are `.level 1.1`, general register syntax, and completer parsing; it integrates as positive-path parser/encoder coverage, with limited value for edge immediates or operand-boundary validation because no expected bytes or corner constants are present.
