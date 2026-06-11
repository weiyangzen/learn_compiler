# Research: sources/binutils-gdb/gas/testsuite/gas/arc/st.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/st.s`
Purpose: store and auxiliary-store syntax coverage. Important symbols/config: `st/stb/st.a/stw.a`, absolute and symbol addresses, `.di` variants, local-label expression store, and `sr` forms to AUX regs/immediates. Dependencies: store addressing parser, symbol references, and `sr` syntax. Integration role: broad positive coverage for store-side addressing modes. Risks/study: mixes memory and AUX stores, so keep families separate when studying.
