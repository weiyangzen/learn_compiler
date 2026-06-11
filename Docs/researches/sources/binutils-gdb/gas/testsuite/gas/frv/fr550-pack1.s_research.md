# Research: sources/binutils-gdb/gas/testsuite/gas/frv/fr550-pack1.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/frv/fr550-pack1.s`
Purpose: small packetization test for FR550 conditional FP move packing. Symbols/config: `.p` forms of `cfmovs` versus one non-packed `cfmovs`. Dependencies/integration: checks whether packet suffix handling and class restrictions are preserved for FR550. Risks/study: minimal coverage, so it is best read as a targeted regression.
