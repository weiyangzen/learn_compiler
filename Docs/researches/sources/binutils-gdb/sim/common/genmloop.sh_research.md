# Research: sources/binutils-gdb/sim/common/genmloop.sh

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/genmloop.sh`
- Purpose: generates simulator execution-engine fragments `eng*.hin` and `mloop*.cin` from a sectioned input file and a large set of engine-selection options.
- Important symbols/configuration: option parsing controls `type`, `fast`, `scache`, `pbb`, `parallel`, `switch`, `cpu`, `prefix`, `infile`, and output prefixes/suffixes; `load_infile_section` shells out to the input script to inject named sections like `init`, `extract-scache`, `full-exec-pbb`; emitted macros include `WITH_FAST`, `WITH_SCACHE_PBB_*`, `HAVE_PARALLEL_INSNS`, and `WITH_SEM_SWITCH_*`.
- Dependencies/integration: tightly coupled to the CGEN-generated simulator pipeline, `mainloop.in`-style input sections, and `lineno.sh`/`sed` substitution for stable `#line` output.
- Risks/study notes: the script is a code generator, not just a wrapper, so option combinations directly change generated ABI/control flow; fast simple mode is explicitly unimplemented; several code paths rely on GCC-only label/switch support; the structure is large and stateful, so debugging generated output is easier if you map back through section names and emitted `#line` directives.
