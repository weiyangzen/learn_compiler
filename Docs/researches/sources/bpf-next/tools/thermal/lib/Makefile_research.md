# Research: sources/bpf-next/tools/thermal/lib/Makefile

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/lib/Makefile`
- Purpose: builds and installs the `libthermal_tools` shared/static library and pkg-config metadata.
- Important symbols/config: version triplet `0.0.2`, architecture-sensitive `lib` vs `lib64`, includes from `tools/scripts` and `tools/build`, outputs `libthermal_tools.so.$(VERSION)` and `.a`.
- Dependencies: kernel tools build system, libnl headers, `tools/lib/thermal/include`.
- Integration role: foundational build recipe for thermal userland utilities in this subtree.
- Risks: `override CFGLAS += ...` looks like a typo for `CFLAGS`/`LDFLAGS`, so those lines may be ineffective. Install targets also depend on external templates and docs not shown here.
- Study notes: the library is intended for reuse by `thermal-engine` and `thermometer`.
