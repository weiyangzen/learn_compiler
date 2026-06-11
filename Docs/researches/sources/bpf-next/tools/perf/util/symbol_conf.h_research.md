# Research: sources/bpf-next/tools/perf/util/symbol_conf.h

Source group: `group-004562-d33969fed3a3`
Grouped report: `Docs/researches/groups/group-004562-d33969fed3a3_research.md`

## `sources/bpf-next/tools/perf/util/symbol_conf.h`
- Purpose: declares the global configuration struct controlling symbol loading, filtering, demangling, annotation, display, and addr2line behavior.
- Important symbols/config: `struct symbol_conf` fields such as `try_vmlinux_path`, `ignore_vmlinux_buildid`, `demangle`, `demangle_kernel`, filter lists, `symfs`, `parallelism_filter`, `addr2line_style`, and `time_quantum`.
- Dependencies: bitmap support, `perf.h`, and forward declarations for filter list types.
- Integration role: shared mutable settings object used throughout symbol loading and report formatting code.
- Risks: very wide configuration surface; many booleans imply cross-coupled behavior and order-sensitive initialization.
- Study notes: this header is the reference for which user options can materially change symbol resolution paths.
