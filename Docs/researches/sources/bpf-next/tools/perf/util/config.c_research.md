# Research: sources/bpf-next/tools/perf/util/config.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/config.c`
- Purpose: full perf config parser/loader and config-set collector, including defaults for multiple subsystems.
- Important symbols/config: global `stat_config`, `buildid_dir`, `config_set`; parser pipeline `perf_parse_file` -> callback; typed parsers `perf_config_u64/int/u8/bool`; default dispatch `perf_default_config`; config-set constructors and iterators; `set_buildid_dir`, `perf_config_scan`, `perf_config_get`.
- Dependencies: file I/O, env vars, path helpers, subcmd/system path helpers, and many subsystem-specific callbacks (`perf_callchain_config`, `perf_hist_config`, `addr2line_configure`, stat config, build-id config).
- Integration role: central config ingestion point for perf, supporting system config, per-user config, exclusive config files, and an in-memory structured representation for later rewrites/queries.
- Risks: parser is handwritten and stateful; malformed quoting/escapes abort the file; `perf_config_set__init` appears to leave `ret` as `-1` even after successful loads, though callers currently ignore that result in visible code; global parser state (`config_file_name`, line number, etc.) is not thread-safe.
- Study notes: config keys are section/item pairs normalized to lowercase section names; unit suffixes `k/m/g` apply to integer parsers. Ownership tracking via `from_system_config` is preserved per section/item.
