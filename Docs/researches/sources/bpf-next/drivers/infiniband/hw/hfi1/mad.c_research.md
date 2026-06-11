# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/mad.c

Source group: `group-001982-b45305ce3a06`
Grouped report: `Docs/researches/groups/group-001982-b45305ce3a06_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/mad.c`
- Purpose: large MAD processor for HFI1, covering OPA/IB subnet management, performance management, trap generation, port state transitions, counter reporting/clearing, congestion control, and validation logic.
- Important symbols/configuration:
  - Generic helpers: `reply()`, `smp_length_check()`, `check_mkey()`, `is_local_mad()`, `opa_local_smp_check()`, `hfi1_pkey_validation_pma()`.
  - Trap subsystem: `struct trap_node`, trap queues per priority class, `send_trap()`, `hfi1_handle_trap_timer()`, and specific trap emitters such as `hfi1_bad_pkey()`, `hfi1_cap_mask_chg()`, `hfi1_sys_guid_chg()`.
  - Port/state management: transition tables `physical_state_transitions` and `logical_state_transitions`, plus `set_port_states()` and `__subn_set_opa_portinfo()` enforcing legal OPA state changes.
  - OPA SMA handlers: `__subn_get/set_opa_*` functions for NodeDesc, NodeInfo, PortInfo, PKey table, SC/SL/VL maps, PSI, cable info, buffer control, VL arbitration, LED info, congestion settings, congestion logs, CC tables, and aggregate MADs.
  - PMA handlers: `pma_get_opa_portstatus()`, `pma_get_opa_datacounters()`, `pma_get_opa_porterrors()`, `pma_get_opa_errorinfo()`, and corresponding clear/set handlers; legacy IB PMA is handled by `process_perf()`.
  - Counter conversion helpers: `tx_link_width()`, `get_xmit_wait_counters()`, `a0_portstatus()`, `a0_datacounters()` convert raw wait counters into flit-time units and apply hardware-specific corrections.
  - Top-level dispatch: `hfi1_process_mad()` selects OPA vs IB base version, then `hfi1_process_opa_mad()` / `hfi1_process_ib_mad()` branch on management class and method.
- Dependencies: deep integration with `hfi.h`, `qp.h`, `mad.h`, `trace.h`, RDMA core types, device CSR/counter helpers, FM table helpers, QP/port state helpers, timer/workqueue infrastructure, and congestion-control state stored in `struct hfi1_pportdata`.
- Integration role: this is the control-plane implementation for HFI1. It is the bridge between incoming MADs from the RDMA core and device configuration/state/counter side effects. Many user-visible management behaviors terminate here.
- Risks:
  - Very broad surface area; small mistakes can violate OPA/IB management semantics or break interoperability.
  - Numerous paths validate length, attr_mod, and port masks manually; off-by-one or mask mistakes would be protocol-visible.
  - Concurrency is mixed: RCU, spinlocks, timers, and device state transitions all interact here.
  - Several operations intentionally ignore unsupported fields or return zeroed data in some cases; behavior must match spec expectations exactly.
  - Counter reset and error-info reset logic is split across PMA handlers and link-up handling (`clear_linkup_counters()`), which is easy to regress.
- Study notes: best approached by subsystem:
  - MAD dispatch and validation first.
  - OPA SMA get/set families second.
  - PMA/counter reporting third.
  - Trap/congestion-control subsystems last.
  The file contains many spec-derived tables and policy decisions; those are the highest-value spots to cross-check against protocol documentation.
