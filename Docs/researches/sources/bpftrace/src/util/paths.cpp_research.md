# Research: sources/bpftrace/src/util/paths.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/paths.cpp`
Implements binary/path resolution: mount-namespace-aware executable lookup, wildcard expansion, ELF/shared-object validation, archive path detection, `$PATH`/near-self discovery, inode queries, canonicalization, pid-root path rebasing, and suffix-path matching. Depends on libelf, glob, filesystem, `/proc`, string utilities, and `Result`. Integration role: probe target resolution for uprobes/USDT and tool/runtime helper lookup. Risks: “unsafe mode” intentionally accepts any existing non-wildcard file, not just ELF; namespace comparison errors are silently ignored in some paths; wildcard expansion ignores per-entry errors.
