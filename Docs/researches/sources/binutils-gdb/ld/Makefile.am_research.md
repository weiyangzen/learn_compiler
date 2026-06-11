# Research: sources/binutils-gdb/ld/Makefile.am

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/ld/Makefile.am`
- Purpose: Automake source for building GNU `ld`, generating emulation sources, docs, tests, plugins, and install rules.
- Important configuration: toolchain regeneration overrides for `YACC`/`LEX`; zlib/jansson/zstd integration; target-tool compiler discovery (`CC_FOR_TARGET`, `CXX_FOR_TARGET`); emulation selection via `EMUL`, `EMULATION_OFILES`, generated `ldemul-list.h`; `GENSCRIPTS` drives `e*.c` linker-script/emulation source generation.
- Dependencies/integration: ties `ld` to `bfd`, `libiberty`, optional `libctf`, generated parsers (`ldgram`, `ldlex`, `deffilep`), DejaGnu tests, dummy plugins, and installed `ldscripts`. It also bakes config-derived values into `ldmain.o` and `ldfile.o`.
- Build risks: very generation-heavy. Correct builds depend on configure substitutions, generated headers being ready early, and special rules disabling `-Werror` around yacc/flex outputs. Cross/native behavior changes via many shell fragments and install symlink fallbacks.
- Study notes: the large `ALL_EMULATION_SOURCES` and `ALL_64_EMULATION_SOURCES` lists show `ld`’s architecture fanout. The `e%.c` rule plus `genscripts.sh` is the key mechanism for per-target emulation glue generation.
