# Research: sources/bpf-next/include/scsi/libfcoe.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/libfcoe.h`
Purpose: shared libfcoe control-plane/data-path declarations for FCoE LLDDs. Key symbols are FIP state/mode enums, `struct fcoe_ctlr` for controller/FIP lifecycle, `struct fcoe_fcf` for discovered forwarders, `struct fcoe_rport` for VN2VN peers, `struct fcoe_transport` for transport registration, and `struct fcoe_port` / `struct fcoe_percpu_s` for per-port and per-CPU receive context. Dependencies are Ethernet/networking kernel APIs, libfc, FC/FCoE protocol headers, workqueues, timers, and sysfs device wrappers. Integration role: this is the contract between common FCoE code and low-level drivers via callbacks like `send`, `update_mac`, `get_src_addr`, plus transport attach/detach and sysfs create/destroy entry points. Risks/study notes: several fields are concurrency-sensitive (`ctlr_mutex`, `ctlr_lock`, timer/work state, skb queues); comments explicitly encode allocation/layout assumptions such as `fcoe_ctlr_priv()` and the `fcoe_ctlr` plus `fcoe_ctlr_device` co-allocation rule; constants like `FCOE_MTU`, FIP delays, and module alias helpers affect ABI/module behavior.
