# Research: sources/binutils-gdb/sim/testsuite/bfin/se_loop_ppm_1.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_ppm_1.S`
Purpose: extension of `se_loop_ppm.S` that adds independent instructions immediately after each `LSETUP`, testing whether loop setup coexists correctly with nearby arithmetic in the pipeline. It still runs through IVG15 under the standard operating harness.

Important symbols/configuration: each `LSETUP` is followed by `R0 += 1; R4 += 3; R5 += 5;` before the loop body label. The actual loop forms mirror the base test, covering both `LC0` and `LC1` and multiple body sizes. `USER_CODE` again only calls `dbg_pass`.

Dependencies: same macro/includes and EVT/MMR bootstrap as the other loop PPM files. Register initialization to zero is important here because the test mutates many GPRs without later explicit reset.

Integration role: simulator hazard test for loop setup plus adjacent ALU instructions, likely targeting dispatch/writeback timing around `LSETUP`. It broadens the base loop coverage into a more pipeline-sensitive case.

Risks: lack of `CHECKREG` means the arithmetic instructions are only useful if they trigger a control-flow bug. Because the added instructions are before loop labels, a bad simulator could silently execute them the wrong number of times unless it also breaks control flow.

Study notes: compare directly against `se_loop_ppm.S`; the only substantive difference is the extra instruction trio after every loop setup, which isolates a scheduling hazard.
