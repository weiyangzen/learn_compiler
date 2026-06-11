# Research: sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_mac.c

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_mac.c`
Programs Sunplus switch/MAC registers: global hardware init, port enable/disable, software reset, MAC address table add/delete, and RX filter mode. It sits between probe/open paths and raw register ABI; study the register programming order and memory barriers, and treat the bit-inversion logic in `spl2sw_mac_rx_mode_set()` plus the fixed `MAC_W_LAN_PORT_0` use in `spl2sw_mac_addr_del()` as review points.
