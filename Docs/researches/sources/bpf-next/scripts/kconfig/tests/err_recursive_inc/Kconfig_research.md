# Research: sources/bpf-next/scripts/kconfig/tests/err_recursive_inc/Kconfig

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/tests/err_recursive_inc/Kconfig`
Purpose: top-level fixture for recursive `source` inclusion errors. Key configuration: `source "Kconfig.inc1"`. Dependencies: include tracking in `util.c:file_lookup()` and parser inclusion logic outside this snippet. Integration role: minimal entrypoint to trigger recursive include detection. Risks/study notes: the real cycle is in unseen included files; only this trigger file is visible here.
