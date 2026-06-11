# Research: sources/binutils-gdb/gdb/features/rx.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/rx.xml`
Declarative RX target description defining the same two flag layouts and special registers. Important configuration is the exact flag-field mapping for `psw_flags` and `fpsw_flags`, plus the choice of pointer-like types for `r0`, `usp`, `isp`, `intb`, and code pointers for `pc`, `bpc`, `fintv`. It serves as the schema source for the generated C and as readable documentation of RX machine state. Risk is mainly semantic drift between architectural manuals and this encoded bitfield layout.
