# Research: sources/binutils-gdb/sim/testsuite/sh/pshar.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/pshar.s`
Purpose: register-count version of DSP arithmetic shift `psha x0, y0, x0`, using packed count values in `y0` and negation to test reverse shifts. Important structure mirrors `pshai.s` but also exercises `pneg` and register-sourced shift decoding. Risk: same ambiguity around very large counts remains.
