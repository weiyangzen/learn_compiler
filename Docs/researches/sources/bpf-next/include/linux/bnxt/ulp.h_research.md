# Research: sources/bpf-next/include/linux/bnxt/ulp.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bnxt/ulp.h`
- Purpose: public kernel header for the Broadcom `bnxt` Ethernet driver’s ULP interface, mainly for RDMA/FW control auxiliary devices and shared interrupt/resource management.
- Important symbols:
  - `enum bnxt_auxdev_type` identifies auxiliary child devices (`RDMA`, `FWCTL`).
  - `struct bnxt_aux_priv` wraps `auxiliary_device` plus backpointer to `bnxt_en_dev`.
  - `struct bnxt_msix_entry` describes MSI-X vector/ring/db mapping shared with ULPs.
  - `struct bnxt_ulp_ops` is the callback vtable; `ulp_async_notifier()` is explicitly BH-context and non-sleepable.
  - `struct bnxt_fw_msg` is a generic firmware request/response envelope.
  - `struct bnxt_ulp` stores ULP registration state, async-event bitmap, and MSI-X count.
  - `struct bnxt_en_dev` is the exported L2-facing device descriptor with flags, BAR/db geometry, MSI-X/context counts, and `en_dev_lock`.
- Configuration/state:
  - Capability/resource flags in `bnxt_en_dev->flags` encode RoCE version support, VF mode, resource-limiting, and ULP stopped state.
  - Constants bound RoCE MSI-X usage (`BNXT_MAX_ROCE_MSIX`, VF/PF-specific minima/maxima).
- Dependencies: `linux/auxiliary_bus.h`, RCU access (`__rcu`, `rcu_access_pointer`), PCI/netdevice types, mutexes, and forward-declared `bnxt`/firmware async completion structs.
- Integration role: acts as the contract between the core NIC driver and upper-layer consumers, including lifecycle (`bnxt_register_dev()`, `bnxt_unregister_dev()`), IRQ stop/restart, async event registration, firmware messaging, and auxiliary-device add/del/init flows.
- Risks:
  - `bnxt_ulp_registered()` dereferences `edev->ulp_tbl->ulp_ops` without checking `ulp_tbl`; callers must ensure `ulp_tbl` exists.
  - BH-context callback constraints are easy to violate.
  - Resource counts/flags are shared mutable state and rely on external locking/RCU discipline.
- Study notes: read this together with the `bnxt` implementation that populates `ulp_tbl`, handles SR-IOV (`bnxt_ulp_sriov_cfg()`), and allocates auxiliary IDs.
