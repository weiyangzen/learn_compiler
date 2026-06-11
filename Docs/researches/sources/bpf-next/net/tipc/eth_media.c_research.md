# Research: sources/bpf-next/net/tipc/eth_media.c

Source group: `group-004149-c024881aa93f`
Grouped report: `Docs/researches/groups/group-004149-c024881aa93f_research.md`

## `sources/bpf-next/net/tipc/eth_media.c`
- Purpose: Ethernet media adapter for TIPC bearer operations.
- Important symbols/config: conversion helpers `tipc_eth_addr2str()`, `tipc_eth_addr2msg()`, `tipc_eth_raw2addr()`, `tipc_eth_msg2addr()`, and exported `eth_media_info`.
- Dependencies/integration: plugs into generic bearer/media code via function pointers like `tipc_l2_send_msg`, `tipc_enable_l2_media`, and `tipc_disable_l2_media`.
- Risks: assumes fixed `ETH_ALEN` layout and TIPC media-info offsets; any mismatch in discovery-message encoding would break peer addressing.
- Study notes: minimal logic; mostly a format shim plus default link priority/tolerance/window registration.
