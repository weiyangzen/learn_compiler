# Research: sources/bpf-next/tools/testing/scatterlist/Makefile

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/scatterlist/Makefile`
Purpose: build recipe for a standalone scatterlist test harness with sanitizers enabled. Important configuration is `-fsanitize=address`/`-fsanitize=undefined`, optional `-m32`, generated local copies of `scatterlist.c` and `linux/scatterlist.h`, and the `include` target that synthesizes minimal header scaffolding. Integration role: adapts kernel `lib/scatterlist.c` into userspace by text-stripping `static`/`inline` and fabricating missing headers; risk is that sed-based source rewriting can diverge from kernel semantics. Study note: the makefile itself is part of the shim layer, not just a normal build script.
