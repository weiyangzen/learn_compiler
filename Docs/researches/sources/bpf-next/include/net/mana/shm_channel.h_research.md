# Research: sources/bpf-next/include/net/mana/shm_channel.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/mana/shm_channel.h`
Purpose: shared-memory bootstrap channel interface for MANA/GDMA VF setup/teardown. Important symbols are aperture sizing macros, `struct shm_channel`, and the `mana_smc_*` init/setup/teardown prototypes. Dependencies are device/MMIO types; integration role is very early hardware bootstrap before the regular HWC path is fully established. Risks/study notes: constants imply a tiny fixed register aperture (256 bits), so protocol packing is constrained and likely firmware-defined.
