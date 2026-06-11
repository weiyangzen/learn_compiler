# Research: sources/bpf-next/drivers/net/ethernet/airoha/airoha_ppe.c

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/airoha/airoha_ppe.c`
- Implements PPE flow offload management: FE/PPE hardware initialization, flow rule translation, FOE hash table management, NPU-assisted stats/offload setup, and exported callbacks consumed by the Ethernet driver and offload clients.
- Important symbols: flow-table `rhashtable_params`, `airoha_ppe_hw_init()`, flow mangle helpers, FOE entry preparation/hash/commit paths, `airoha_ppe_flow_offload_replace/destroy/stats()`, `airoha_ppe_check_skb()`, `airoha_ppe_init()/deinit()`, and exported `airoha_ppe_get_dev()/put_dev()`.
- Dependencies: flow dissector / TC flower APIs, IPv4/IPv6 helpers, DSA support, NPU exported API, FE register macros from `airoha_regs.h`, RCU, spinlocks, mutexes, and coherent DMA memory for FOE/stat tables.
- Integration role: translates software flow rules into hardware FOE entries, tracks L2/L3/subflow ownership in software hash tables, mirrors stats between local memory and NPU-shared counters, and updates FE port/CPU port configuration during PPE bring-up.
- Risks/study notes: offload only proceeds after `DEV_STATE_REGISTERED`; entry matching and hash derivation are hardware-specific and fragile; SRAM entry writes depend on polling ACK bits correctly; stats handling rewrites forwarding fields for accounting, so understanding that mutation path is important when debugging unexpected forwarding behavior.
