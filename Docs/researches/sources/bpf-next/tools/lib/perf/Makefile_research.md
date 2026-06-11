# Research: sources/bpf-next/tools/lib/perf/Makefile

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/Makefile`
- Purpose: build/install/test rules for `libperf` shared and static libraries.
- Important symbols/configuration: version triplet (`0.0.1`), `LIBPERF_SO`, `LIBPERF_A`, `LIBAPI`, include paths, `-fPIC`, hidden visibility, `VERSION_SCRIPT := libperf.map`, `make-tests`, `install_*` targets.
- Dependencies: kernel tools build system includes, `tools/lib/api` static library, generated `libperf.pc`, and documentation subtree for install docs.
- Integration role: orchestrates building library objects, linking against `libapi.a`, running static/shared tests, and installing public/internal headers.
- Risks/study notes: install paths depend on `LP64` and `prefix`; shared link uses version script and symlink chain; tests run both static and `LD_LIBRARY_PATH=.` dynamic variants.
