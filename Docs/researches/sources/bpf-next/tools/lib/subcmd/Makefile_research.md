# Research: sources/bpf-next/tools/lib/subcmd/Makefile

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/subcmd/Makefile`
Purpose: builds and installs `libsubcmd.a` and its public headers for the subcommand framework. Important configuration: `DEBUG` controls optimization, `WERROR` is on by default, `LP64` selects `lib` vs `lib64`, and `OUTPUT`/`srctree` are threaded through the build includes. Dependencies/integration: includes shared tooling makefiles and builds `libsubcmd-in.o` through the common `tools/build/Makefile.include` flow. Risks/study notes: `clean` uses `find ... | xargs rm`, so odd filenames would be awkward; installation logic copies archives and selected headers only, not shared-library artifacts.
