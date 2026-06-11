# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/Makefile

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/Makefile`
Purpose: Kbuild manifest for RMNET. It links `rmnet.o` from config, VND, handler, and MAP data/command objects when `CONFIG_RMNET` is enabled. Study note: only `rmnet_config.o` and `rmnet_config.h` are visible here, so several referenced behaviors live outside this prompt.
