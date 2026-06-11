# Research: sources/binutils-gdb/ld/testplug3.c

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testplug3.c`
Variant of the previous test plugin that releases the input file during `onclaim_file` instead of later. Key behavior is immediate `tv_release_input_file` after claiming and symbol registration. Integration role is validating that `plugin.c` tolerates early release from the claim hook. Risk/study: it deliberately probes a lifetime corner case that real plugins may mishandle.
