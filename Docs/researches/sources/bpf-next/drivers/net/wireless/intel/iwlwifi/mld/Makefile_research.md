# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/Makefile

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/Makefile`
Build manifest for the `iwlmld` object set, gated by `CONFIG_IWLMLD`, with optional `debugfs.o`, `led.o`, `d3.o`, and `tests/` subdir depending on kernel config. `subdir-ccflags-y += -I$(src)/../` exposes parent include paths across the MLD submodule.

Its role is purely integration/build wiring, but it also shows the rough subsystem decomposition: scan, tx/rx, BA, AP, power, MLO, time sync, FTM, NAN, etc. Study note: any new MLD compilation unit must be added here or it remains dead code.
