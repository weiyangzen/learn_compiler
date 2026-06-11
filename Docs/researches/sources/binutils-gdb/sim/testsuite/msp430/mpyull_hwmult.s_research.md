# Research: sources/binutils-gdb/sim/testsuite/msp430/mpyull_hwmult.s

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/msp430/mpyull_hwmult.s`
- Purpose/config: MSP430 hardware-multiplier regression for unsigned widening 32x32->64 multiplication, targeting both classic 32-bit and F5-series register maps. It checks `0xffff_fffc * 2 = 0x1fffffff8` by inspecting result registers.
- Key symbols/deps/integration/risks: important configuration is the explicit `.set` register addresses for both multiplier blocks; the test uses memory-mapped `MOV.W`/`CMP.W`. Integration role is peripheral-model validation inside the simulator; risk is hardware-model/address-map specificity rather than core CPU logic.
