# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/input_formatter.c

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/input_formatter.c`
Host control/readback for input formatter and stream-to-memory blocks: reset, FIFO blocking mode, switch-state readout, detailed IF state snapshots, and BIN mode state snapshots. It integrates `system_global.h`, `gp_device`, and IF register defs; key risks are the metadata-related reset workaround that skips reset for BIN-copy IFs and the fact that `if_input_switch_map` is not populated here despite being present in the state struct.
