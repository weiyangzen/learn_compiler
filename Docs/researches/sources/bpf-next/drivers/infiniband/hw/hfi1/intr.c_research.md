# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/intr.c

Source group: `group-001981-12cddfab4ddf`
Grouped report: `Docs/researches/groups/group-001981-12cddfab4ddf_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/intr.c`
- Purpose: small interrupt-side helpers for management permission setup, link up/down completion handling, and waking userspace waiters on receive/urgent events.
- Important symbols/configuration: `handle_linkup_change()`, `handle_user_interrupt()`, `set_mgmt_allowed()`, `add_full_mgmt_pkey()`, `signal_ib_event()`, `LINK_UP_DELAY`.
- Dependencies: 8051 config/status reads, link-state helpers (`set_up_vau`, `set_up_vl15`, `assign_remote_cm_au_table`, `get_linkup_link_widths`, `start_freeze_handling`), pkey/event helpers, and RDMA core event dispatch.
- Integration role: finalizes state transitions that happen after hardware raises link-related interrupts. It updates `hfi1_pportdata` link/neighbor fields, optionally installs the full management pkey, notifies userspace through event bits, and signals IB core events. `handle_user_interrupt()` is the glue between hardware packet arrival and blocked `poll()` callers in `file_ops.c`.
- Risks: behavior depends on whether quick-linkup or simulator mode bypasses normal VerifyCap sequencing; `handle_user_interrupt()` only wakes one class of waiter per interrupt due to `if/else if`; pkey mutation occurs during link-up state handling and must stay consistent with later IB config programming.
- Study notes: this file is best read together with `file_ops.c` poll/event paths and `init.c` link bring-up. It is intentionally narrow but sits at critical synchronization points between hardware state, userspace waiters, and IB core notifications.
