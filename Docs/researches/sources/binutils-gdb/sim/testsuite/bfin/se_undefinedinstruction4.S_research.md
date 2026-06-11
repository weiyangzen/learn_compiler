# Research: sources/binutils-gdb/sim/testsuite/bfin/se_undefinedinstruction4.S

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_undefinedinstruction4.S`
Same harness pattern as the previous file, but aimed at 64-bit undefined supervisor-mode instructions: the payload is emitted as four-word bundles and `XHANDLE` skips `RETX += 8`, with final expectation `CHECKREG(r5, 256)`. Integration is through the same event-table setup and OS-mode simulator environment; the visible risk is comment drift (`COUNT = 6406`, `COUNT = 6662`, and “count of all 16 bit UI's” do not align cleanly with the asserted `256`), so this is best read as a decoder regression corpus rather than hand-maintainable logic.
