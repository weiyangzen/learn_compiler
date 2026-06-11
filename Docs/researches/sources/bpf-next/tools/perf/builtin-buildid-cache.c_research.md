# Research: sources/bpf-next/tools/perf/builtin-buildid-cache.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/builtin-buildid-cache.c`
- Purpose: manages perf’s build-id cache: add/remove/update/list/purge cached DSOs and kernel kcore snapshots, and report missing cache entries for a perf session.
- Important symbols/config: kcore helpers `build_id_cache__kcore_buildid`, `build_id_cache__kcore_existing`, `build_id_cache__add_kcore`; file operations `build_id_cache__add_file/remove_file/update_file`; purge/list/report helpers; `perf_buildid_cache_config()` handles `buildid-cache.debuginfod`; `cmd_buildid_cache()` parses mutually interacting maintenance options.
- Dependencies: build-id cache subsystem, `nsinfo` mount-namespace switching, perf session/symbol/env utilities, strlists, proc/kallsyms/module comparison helpers, optional debuginfod configuration.
- Integration role: maintenance command for populating and validating the cache used by later symbol resolution and debug artifact lookup.
- Risks: many operations continue on per-item failures with warnings rather than hard-stop; kcore snapshot directory cleanup on failure is best-effort; namespace-sensitive build-id reads depend on correct `nsinfo__mountns_enter/exit` pairing.
- Study notes: kcore handling is distinct from normal ELF caching: it keys by synthesized kernel build-id and also tries to deduplicate based on module list plus kallsyms relocation identity.
