# Research: sources/binutils-gdb/sim/bfin/machs.h

Source group: `group-000597-142fb4819ee4`
Grouped report: `Docs/researches/groups/group-000597-142fb4819ee4_research.md`

## `sources/binutils-gdb/sim/bfin/machs.h`
- Purpose: shared Blackfin machine/model declarations and MMR base/size constants.
- Important symbols: `struct bfin_board_data` for silicon revision and supplemental board file state; prototypes for `bfin_model_cpu_init`, `bfin_model_get_chipid`, `bfin_model_get_dspid`; exported `bfin_sim_machs`; extensive `BFIN_COREMMR_*` and `BFIN_MMR_*` constants.
- Integration role: consumed by model/device code to agree on register block addresses and lengths, and by simulator setup code to carry board-specific option state.
- Risks: some size constants are approximate by comment, notably `BFIN_MMR_OTP_SIZE`; these constants define address-map ABI, so mismatches propagate widely.
- Study notes: `CPU_MODEL_NUM(cpu)` is just a convenience macro over the simulator’s model object.
