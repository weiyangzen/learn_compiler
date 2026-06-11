# Research: sources/bpf-next/include/linux/lapb.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/lapb.h`
Public kernel LAPB interface: error/status constants, mode flags (`STANDARD/EXTENDED`, `SLP/MLP`, `DTE/DCE`), callback registration struct, runtime parameter struct, and the exported control/data entry points (`lapb_register`, `lapb_connect_request`, `lapb_data_received`, etc.). It depends on `sk_buff`, timers, and `net_device`.

Integration role is the contract between network drivers/protocol users and the LAPB core. Risks are callback contract mismatches and state/timer configuration errors in `lapb_parms_struct`; this header alone shows that LAPB is callback-driven and per-net-device.
