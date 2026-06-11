# Research: sources/bpf-next/tools/perf/util/dso.c

Source group: `group-004550-754b3e0f2853`
Grouped report: `Docs/researches/groups/group-004550-754b3e0f2853_research.md`

## `sources/bpf-next/tools/perf/util/dso.c`
- Purpose: foundational DSO implementation covering naming, build-id and binary-type resolution, namespace-aware path lookup, decompression, cached file IO, ELF machine probing, and symbol byte extraction.
- Key pieces: `dso__read_binary_type_filename()` resolves many debug/symbol source layouts; `__kmod_path__parse()` and decompression helpers classify kernel modules; global `_dso__data_open_lock` plus `dso__data_get_fd()`/`dso__data_read_offset()` implement shared fd caching and page-sized RB-tree data caching; `dso__read_e_machine()` and `dso__read_symbol()` support arch/disassembly code.
- Dependencies/integration: central to `map`, `symbol`, `dsos`, `machine`, `srcline`, `annotate`, optional libbpf/libdw, compression backends, and mount namespace helpers.
- Risks/study notes: concurrency is nontrivial because global fd-cache state and per-DSO state interact; cached writes only mutate the in-memory cache, not the file; temporary decompression files are created under `/tmp`; `binary_type` and `symtab_type` are separate concepts and code paths rely on that distinction.
