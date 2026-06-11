# Research: sources/bpf-next/tools/lib/thermal/libthermal.map

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/thermal/libthermal.map`
Purpose: linker version script controlling the exported libthermal shared-library ABI. Important symbols/configuration: version node `LIBTHERMAL_0.0.1`, explicit global symbol list matching the public API, and `local: *;` to hide everything else. Dependencies/integration: used by the shared-library link rule in the Makefile. Risks/study notes: any public API addition must be reflected here or it stays hidden from the shared object.
