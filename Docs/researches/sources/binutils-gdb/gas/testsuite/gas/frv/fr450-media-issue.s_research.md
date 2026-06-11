# Research: sources/binutils-gdb/gas/testsuite/gas/frv/fr450-media-issue.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/frv/fr450-media-issue.s`
Purpose: hazard/packing regression for FR450 media instruction classes `M1`..`M6`. Symbols/config: comments explicitly mark first-packet class and whether the following instruction should be `ok` or `error`; `.p` packetized forms are central. Dependencies/integration: tests scheduler/packet-compatibility validation inside the assembler, not just opcode parsing. Risks/study: correctness depends on emitted diagnostics matching media pairing rules.
