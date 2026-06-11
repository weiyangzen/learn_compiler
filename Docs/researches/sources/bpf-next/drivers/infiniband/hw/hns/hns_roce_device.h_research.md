# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_device.h

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_device.h`
Purpose: central internal header defining device capabilities, core resource structs, hardware-op vtable, constants, and function prototypes for the HNS RoCE driver.

Important symbols/configuration: revision IDs `HIP08`/`HIP09`; capability flags such as `CQ_RECORD_DB`, `SRQ`, `XRC`, `BOND`, `LIMIT_BANK`; resource structs for UAR, ucontext, PD/XRCD, MR/MTR, CQ/SRQ/QP, EQ, HEM tables, command queue, bond-related helpers, and DFX counters. `struct hns_roce_hw` is the hardware abstraction boundary. Inline helpers handle type conversion, buffer address math, HEM sizing, DSCP extraction, and netdev/bus lookup.

Dependencies: PCI, RDMA core, HNS ABI, and local headers like `hns_roce_debugfs.h`.

Integration role: backbone of the subsystem; nearly every source file includes this header.

Risks/study notes: many data-structure invariants live here rather than in comments elsewhere. It is the best starting point for understanding cross-file ownership and lifecycle. Several helpers encode hardware ABI assumptions, such as CQ bank bits and HEM hop semantics.
