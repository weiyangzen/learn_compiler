# Research: sources/bpf-next/include/net/phonet/pn_dev.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/phonet/pn_dev.h`
- Purpose: Phonet netdevice/address/route bookkeeping API.
- Important symbols: `struct phonet_device_list`, `struct phonet_device`, address add/del/get/lookup, route add/del/get/output, notifications, device init/exit, and proc sequence externs.
- Dependencies: list/spinlock, `net`, `net_device`, RCU.
- Integration role: manages per-net namespace Phonet-capable devices, address bitmaps, and simple routing/address-notify integration.
- Risks/study notes: address storage is a 64-bit bitmap, so valid address space here is compact and implementation-specific; route lookup has both RCU and non-RCU accessors.
