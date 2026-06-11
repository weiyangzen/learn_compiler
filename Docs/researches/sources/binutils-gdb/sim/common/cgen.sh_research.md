# Research: sources/binutils-gdb/sim/common/cgen.sh

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen.sh`
- Purpose: shell driver for generating CGEN simulator sources and headers.
- Important symbols/config: actions `arch`, `cpu`, `decode`, `cpu-decode`, `defs`, `desc`; sed-based substitution of `@arch@/@cpu@/@prefix@`; temp files `tmp-$$`; uses `${rootdir}/move-if-change`.
- Dependencies/integration: invokes Scheme generators `cgen-sim.scm` / `cgen-opc.scm`; outputs generated files like `arch.h`, `cpu*.c`, `decode*.c`, `model*.c`, `cpuall.h`.
- Risks: relies on positional-argument discipline and shell portability tricks (`shift` past `$9`); generator/output naming is convention-heavy.
- Study notes: this explains where CGEN-generated simulator files come from and why many names follow predictable suffix patterns.
