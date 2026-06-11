# Research: sources/bpf-next/scripts/kconfig/util.c

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/util.c`
Purpose: small utility module for include-file tracking and growable strings. Key symbols/functions: `file_lookup()` with repeated-include detection, `die_duplicated_include()`, and `gstr` helpers `str_new()/str_free()/str_append()/str_printf()/str_get()`. Dependencies: hashtable support, `autoconf_cmd`, and Kconfig parser inclusion paths. Integration role: `file_lookup()` enforces single inclusion and records source files into the generated dependency command stream; `gstr` is a shared string builder used across help/search/diagnostics. Risks/study notes: include tracking exits immediately on repeat; `gstr` is simple append-only storage without width wrapping logic besides `max_width` field initialization.
