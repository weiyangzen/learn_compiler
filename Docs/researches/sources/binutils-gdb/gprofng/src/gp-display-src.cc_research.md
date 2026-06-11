# Research: sources/binutils-gdb/gprofng/src/gp-display-src.cc

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gp-display-src.cc`
Implements `gprofng display src`, focused on annotated source/disassembly for one object or class file. `er_src` parses command-like options through `Command::get_command`, opens either ELF-ish load objects or raw Java `.class` files (`checkJavaClass`), manages output files, and routes requests to `print_anno_file`, function listing, disassembly, and compiler-commentary configuration. Dependencies include `DbeSession`, `DbeView`, `LoadObject`, `Module`, and `Command`; notable risks are ad hoc output path expansion (`~user` becomes `/home/user`) and dense option-flow logic that treats many malformed combinations by falling into `usage()`.
