# Research: sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-hilo-match.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-hilo-match.s`
Complex MIPS64r6 matching test for `%pcrel_hi/%pcrel_lo` pairs across multiple symbols, local labels, stores, loads, and `jialc`. Key symbols include `__var1`, `__var3`, `var4/5/6`, `func3/4`, and `hilo_match`; its role is verifying linker-visible hi/lo pairing logic in the presence of interleaving and different sections. Risk is mismatching a `%pcrel_lo` to the wrong prior `%pcrel_hi` when several are live at once.
