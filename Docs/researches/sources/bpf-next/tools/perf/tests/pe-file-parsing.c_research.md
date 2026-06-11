# Research: sources/bpf-next/tools/perf/tests/pe-file-parsing.c

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/pe-file-parsing.c`
- Purpose: verifies PE/COFF support in perf when built with libbfd.
- Important symbols/config: `run_dir()` reads a fixed expected build-id from `pe-file.exe`, validates `gnu_debuglink` (`pe-file.exe.debug`), reads the debug file build-id too, loads symbols with `dso__load_bfd_symbols()`, sorts, and looks up `main`.
- Dependencies/integration: gated by `HAVE_LIBBFD_SUPPORT`; depends on `util/build-id.h`, `util/dso.h`, `util/symbol.h`, and test artifacts installed either under `./tests` or `get_argv_exec_path()/tests`.
- Risks/study notes: exact build-id bytes and debuglink name are hardcoded, so the companion PE artifact must stay reproducible.
