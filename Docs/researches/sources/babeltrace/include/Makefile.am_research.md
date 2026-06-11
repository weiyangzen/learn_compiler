# Research: sources/babeltrace/include/Makefile.am

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/Makefile.am`
Purpose: installation manifest for public headers. Important symbols: header groups are split into core API (`babeltrace2`), legacy CTF writer API (`babeltrace2-ctf-writer`), trace IR API, plugin API, and graph/component/message API, each with its own `*_includedir` and `*_HEADERS` list. Dependencies: consumed by Automake install rules and downstream packaging. Integration role: defines the exported header surface and therefore the public development API boundary. Risks/study notes: header list order is not semantic, but omissions/additions here directly affect what downstream consumers can include.
