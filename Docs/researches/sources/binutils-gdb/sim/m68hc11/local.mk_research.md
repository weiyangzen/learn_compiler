# Research: sources/binutils-gdb/sim/m68hc11/local.mk

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/m68hc11/local.mk`
- Purpose: automake fragment for building the `sim/m68hc11` simulator library, run harness, and generated instruction-decoder sources.
- Important symbols/configuration: forces `WITH_TARGET_{WORD,CELL,ADDRESS}_BITSIZE=32` and `WITH_TARGET_WORD_MSB=31` to work around truncation in shared sim code during bank-switched addressing; build outputs include `gencode`, `m68hc11int.c`, `m68hc12int.c`.
- Dependencies/integration: links `interp.o`, generated decoder objects, `interrupts.o`, board/device objects, and common simulator objects into `%D%/libsim.a`; `modules.c` is generated after build outputs; `hw-config.h` is an object dependency barrier.
- Risks/study notes: the 32-bit-address override is ABI-relevant and explicitly compensates for a `sim-common` bug; generated decoder files are build-time critical; the custom `gencode` rules use build-host compiler variables, not target ones.
