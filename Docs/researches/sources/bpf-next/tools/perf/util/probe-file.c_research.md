# Research: sources/bpf-next/tools/perf/util/probe-file.c

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/probe-file.c`
- Purpose: manages tracefs `kprobe_events`/`uprobe_events`, parses current probe definitions, writes add/delete commands, persists probe caches keyed by build-id, and probes tracefs feature availability from `README`.
- Important symbols: `open_trace_file()`, `probe_file__open[_both]()`, `probe_file__get_rawlist()/get_namelist()`, `probe_file__add_event()`, `probe_file__get_events()`, cache lifecycle `probe_cache__new/open/load/add_entry/commit/filter_purge/show_all_caches`, and feature probes like `probe_type_is_available()` and `multiprobe_event_is_supported()`.
- Dependencies/config: heavy coupling to perf probe types (`probe-event.h`), tracefs mount helpers, build-id cache, namespace switching, `strlist`/`strfilter`, and optional SDT scanning under `HAVE_GELF_GETNOTE_SUPPORT`; behavior also depends on globals like `probe_event_dry_run` and `probe_conf`.
- Integration role: this is the persistence and kernel-interface layer between high-level perf probe commands and tracefs/build-id cache storage; it also synthesizes SDT uprobes into the same cache format used by ordinary probes.
- Risks: many writes only check “short write” by length comparison and convert to generic errors; cache commit truncates then rewrites whole file, so rollback only protects individual entry writes, not earlier truncation; `probe_cache__load()` trusts cache file structure; `scan_ftrace_readme()` uses a static one-time cache, so feature detection will not refresh after mount/kernel changes.
- Study notes: SDT handling builds `p:<group>/<name> path:addr(refctr)` commands and fixes arm64 split stack operands; cache file format is line-oriented with `#` for perf probes, `%` for SDT entries, followed by trace-probe lines.
