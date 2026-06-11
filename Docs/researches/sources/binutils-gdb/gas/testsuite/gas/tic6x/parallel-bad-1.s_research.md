# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/parallel-bad-1.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/parallel-bad-1.s`
Purpose: negative syntax test for parallel markers `||` and `||^`, including empty markers, duplicate markers, labels/data after markers, and predicates placed before markers. Integration role is parser error coverage for execute-packet syntax. Risk is diagnostic timing at newline/EOF, which the final case explicitly stresses.
