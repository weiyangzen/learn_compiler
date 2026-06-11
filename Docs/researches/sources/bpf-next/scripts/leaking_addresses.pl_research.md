# Research: sources/bpf-next/scripts/leaking_addresses.pl

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/leaking_addresses.pl`
Purpose: scan `dmesg`, `/proc`, and `/sys` for potential kernel address leaks, with optional raw-output postprocessing and binary scanning against `kallsyms`. Key symbols/functions: CLI flags, `may_leak_address()`, architecture detection helpers, `parse_dmesg()`, `walk()`, `parse_file()`, `parse_binary()`, `format_output()`. Dependencies: Perl modules, live system filesystems, optional kernel config/kallsyms inputs, `dmesg`, architecture-specific heuristics. Integration role: standalone security/audit tool for runtime leak detection rather than build logic. Risks/study notes: intentionally heuristic with many false-positive filters and arch-specific regexes; scan completeness is explicitly limited, especially under `/proc`.
