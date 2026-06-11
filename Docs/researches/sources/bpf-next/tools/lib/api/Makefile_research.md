# Research: sources/bpf-next/tools/lib/api/Makefile

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/lib/api/Makefile`
- Purpose: build/install static `libapi.a` and its public headers.
- Important symbols/config: derives `srctree`, builds `libapi-in.o` via sub-make, archives into `$(OUTPUT)libapi.a`, installs headers under `include/api`, `WERROR` default, `-fPIC`, large-file flags.
- Dependencies: shared tool build infrastructure under `tools/build` and `tools/scripts`.
- Integration role: common utility library for other tools in the tree.
- Risks: `clean` uses `find ... | xargs rm`, which can misbehave on unusual filenames; build behavior depends heavily on included shared make fragments and caller-set vars like `OUTPUT`, `DEBUG`, `LP64`.
- Study notes: library is static-only here; header installation layout mirrors source subdirs (`fd/`, `fs/`).
