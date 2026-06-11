# Research: sources/bpftrace/src/probe_matcher.cpp

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/probe_matcher.cpp`
Purpose: resolves wildcarded or partially specified probes into concrete matches and formats them for listing, including verbose parameter extraction. Important symbols: `get_matches_in_stream`, `get_matches_for_probetype`, `get_matches_for_ap`, `get_probes_for_listing`, `format_matches_for_listing`, and per-source helpers for traceable kernel funcs, BTF-backed fentry/rawtracepoints, DWARF uprobes, and tracepoint format parsing. Dependencies: `BPFtrace`, BTF, kernel/user symbol providers, DWARF parser, demangler, `tracefs`, path and wildcard utilities, plus global `bt_verbose`. Integration: this is the bridge between parsed attach points or `-l` patterns and the actual symbol inventories available from kernel, binaries, BTF, and tracefs. Risks/study notes: behavior is probe-type-specific and ordering-sensitive, especially around BTF availability/module loading, PID-scoped userspace resolution, C++ demangling/parameter stripping, and formatting rules that deliberately quote demangled C++ names for parser compatibility.
