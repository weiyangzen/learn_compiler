# Research: sources/bpf-next/tools/perf/util/symbol.c

Source group: `group-004562-d33969fed3a3`
Grouped report: `Docs/researches/groups/group-004562-d33969fed3a3_research.md`

## `sources/bpf-next/tools/perf/util/symbol.c`
- Purpose: central symbol/DSO orchestration layer: symbol storage, duplicate resolution, name sorting, demangling, kallsyms/vmlinux lookup, kcore map loading, and global symbol configuration init/exit.
- Important symbols/config: global `symbol_conf`, `symbol__new/delete`, `symbols__fixup_end`, `symbols__fixup_duplicate`, `dso__load()`, `dso__load_kallsyms()`, `dso__load_vmlinux()`, `dso__demangle_sym()`, `modules__parse()`, `symbol__init()/exit()`.
- Dependencies: broad integration with DSO/map/machine/nsinfo/build-id/annotation code, demanglers for C++/Rust/OCaml/Java, proc/sysfs access, build-id cache, and optional BFD/libelf backends.
- Integration role: top-level loader/manager that chooses where symbols come from, populates DSO rbtrees, splits kernel/module symbols across maps, and prepares global filters and search paths.
- Risks: large mutable global state and caches; environment-dependent behavior across host/guest/kernel/user cases; many fallback layers can obscure why a particular symbol source was chosen; parsing `/proc/modules` and kallsyms is format-sensitive.
- Study notes: the two main axes are storage/search (`struct symbol` rbtrees plus optional sorted-by-name arrays) and acquisition (`dso__load*` choosing perf map, vmlinux, build-id cache, debuglink, kallsyms, etc.); duplicate resolution prefers non-zero, typed, non-weak, globally bound, less-underscored symbols.
