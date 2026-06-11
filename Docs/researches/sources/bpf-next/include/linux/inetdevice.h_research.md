# Research: sources/bpf-next/include/linux/inetdevice.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/inetdevice.h`
Purpose: core kernel definitions for IPv4 per-interface state and configuration.  
Important symbols: `struct ipv4_devconf`, `struct in_device`, `struct in_ifaddr`, many config accessor macros (`IN_DEV_*`), notifier registration, address lookup helpers, refcount helpers, and mask utilities.  
Dependencies/integration: deep integration with netdevices, RCU, rtnetlink, multicast management, ARP params, timers, sysctls, and per-net defaults.  
Risks/study notes: concurrency model is central here: some accessors require RCU or RTNL, refcount rules are explicit, and many macros combine per-device and per-net settings in nontrivial ways.
