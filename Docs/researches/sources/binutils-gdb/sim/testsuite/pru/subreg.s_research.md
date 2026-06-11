# Research: sources/binutils-gdb/sim/testsuite/pru/subreg.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/pru/subreg.s`
Purpose: checks PRU subregister addressing and carry interaction when mixing `.b0`, `.b1`, and word fields. Key symbols are the two short arithmetic sequences on `r0`, proving both subfield extraction and follow-on `adc` behavior. Risk is narrow byte/word coverage, but it is a compact reference for aliasing rules within a 32-bit register.
