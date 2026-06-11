# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/opa_compat.h

Source group: `group-001982-b45305ce3a06`
Grouped report: `Docs/researches/groups/group-001982-b45305ce3a06_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/opa_compat.h`
- Purpose: local compatibility header for OPA-specific definitions not present in the generic kernel IB core.
- Important symbols:
  - OPA SMA/PMA attribute IDs used by `mad.c`.
  - `OPA_PM_STATUS_REQUEST_TOO_LARGE`.
  - Helpers `port_states_to_logical_state()` and `port_states_to_phys_state()`.
  - `enum opa_port_phys_state`, extending IB physical-state meanings with OPA-specific `OFFLINE` and `TEST`.
- Dependencies: expects OPA port-info types/macros from included kernel headers.
- Integration role: compatibility shim so the driver can implement OPA management behavior without waiting on core-kernel symbol availability.
- Risks: local compatibility headers can diverge from upstream/core definitions over time.
- Study notes: this file is intentionally narrow; it mainly supports the MAD code’s protocol constants and state decoding.
