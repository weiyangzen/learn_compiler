# Research: sources/binutils-gdb/gas/testsuite/gas/sh/sh4al-dsp.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/sh4al-dsp.s`
Purpose: positive, human-authored SH4AL-DSP test emphasizing packetized `movx/movy`, `ldrc`, data-path mode ops, and DSP arithmetic. Important symbols/config: explicit `nopx`/`nopy` labels, `setdmx/setdmy/clrdmxy`, packet pairs, `dct`/`dcf` forms, `pmuls`, `pclr`, `psub`, `pswap`, `prnd`. Dependencies/integration: exercises packet formation, operand-lane legality, and dual-issue DSP instruction semantics. Risks/study notes: complementary to the generated exhaustive file; easier to study for pairing rules.
