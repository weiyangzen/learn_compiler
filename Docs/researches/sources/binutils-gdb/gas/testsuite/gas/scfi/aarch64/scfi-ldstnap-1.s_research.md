# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-ldstnap-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-ldstnap-1.s`
Purpose: SCFI testcase nominally about `ldnp/stnp`, though visible code uses regular `stp/ldp/ldr`. Symbols/config: frame setup, save/restore of `x19/x20`, then post-indexed reload of frame record. Dependencies/integration: general restore tracking and SP writeback. Risks/study: filename suggests broader intent than the visible snippet.
