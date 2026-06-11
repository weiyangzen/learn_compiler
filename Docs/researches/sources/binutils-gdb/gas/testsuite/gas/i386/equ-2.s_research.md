# Research: sources/binutils-gdb/gas/testsuite/gas/i386/equ-2.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/equ-2.s`
Purpose: expression parser regression test for `%` characters inside `.set`/equate expressions. Symbols `s` and especially `t` contain register-like tokens and many `%` escapes, then are referenced repeatedly to ensure stable macro/expression substitution. Integration role is lexer robustness around percent-sign handling.
