# Research: sources/binutils-gdb/sim/testsuite/bfin/se_illegalcombination.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_illegalcombination.S`
Purpose: large raw-encoding regression for 64-bit multi-issue illegal combinations, explicitly marked `# xfail` because model vs hardware agreement is incomplete. `BEGIN` emits dozens of 4-halfword packets covering forbidden search/load-store mixes, dual stores, same-Ireg updates, same-Dreg loads, and packet-destination conflicts across DSP32 ALU/shift/mac/mult families; `XHANDLE` accepts only EXCAUSE `0x22`, skips 8 bytes (`RETX += 8`), and increments `R5`, with `CHECKREG(r5, 53)` as the expected count. Dependencies are the standard supervisor bootstrap and raw `.dw` packet layout; study risk is high because many instructions “can’t assemble” and are maintained only as literal encodings.
