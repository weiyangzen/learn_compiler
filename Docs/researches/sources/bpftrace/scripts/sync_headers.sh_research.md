# Research: sources/bpftrace/scripts/sync_headers.sh

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/scripts/sync_headers.sh`
Purpose: vendor kernel/UAPI headers needed by bpftrace stdlib/C interop from a local Linux tree. Important configuration: `HEADERS` associative array marks required vs optional headers, `ARCHES` enumerates per-arch `asm/` variants, and `sync()` copies then recursively discovers transitive includes via `clang -H`. Dependencies/integration: feeds `src/stdlib/include/**`; specifically handles `asm` indirection and kernel-only headers that transitive discovery misses. Risks/study notes: author explicitly calls the approach fragile; discovery relies on system include behavior rather than pure kernel-tree preprocessing; recursion plus in-place existence checks avoids duplication but can hide stale vendored headers if manual state drifts.
