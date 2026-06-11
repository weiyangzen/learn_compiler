# Research: sources/bpf-next/include/linux/can/can-ml.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/can/can-ml.h`
Purpose: CAN-specific machine-layer private data attached to `net_device` instances. Important symbols are capability flags `CAN_CAP_*`, receive list sizing constants, `struct can_dev_rcv_lists`, `struct can_ml_priv`, and helper accessors for storing/retrieving ML private state. Dependencies are CAN/netdevice/list headers and optional J1939 support; integration role is the network-layer bookkeeping shared by PF_CAN receive dispatch. Risk/study note: `can_set_cap()` overwrites the entire capability mask rather than OR-ing, so callers must provide the final intended set.
