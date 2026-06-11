# Research: sources/binutils-gdb/include/opcode/tic6x-insn-formats.h

Source group: `group-000489-8fac3c289394`
Grouped report: `Docs/researches/groups/group-000489-8fac3c289394_research.md`

## `sources/binutils-gdb/include/opcode/tic6x-insn-formats.h`
- Purpose: declarative instruction-format catalog for TI C6X, again via an inclusion-time macro (`FMT`). It defines both 32-bit and compact 16-bit encodings across D/L/M/S/no-unit instruction classes.
- Important symbols: helper macros for composing field descriptors (`SAT`, `BR`, `DSZ`, `BFLD*`, `COMPFLD`, `FLD`, `CFLDS*`, `SFLDS*`, etc.), followed by many `FMT(...)` entries such as `d_load_store`, `s_branch`, `nfu_loop_buffer`, and numerous compact-format variants. The file ends by undefining all helper macros to avoid namespace leakage.
- Dependencies/integration/risks: this header assumes the existence of `FMT`, `CONCAT2`, `tic6x_field_*`, and compact-field position macros from `tic6x.h`. It is a dense encoding spec rather than executable logic; the main study burden is understanding composite-field assembly and the many near-duplicate compact format variants where a wrong mask/base pair would be hard to spot.
