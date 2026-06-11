# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/t4vf_defs.h

Source group: `group-002439-1b3e1d66960f`
Grouped report: `Docs/researches/groups/group-002439-1b3e1d66960f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/t4vf_defs.h`
Defines the VF-visible register map and module-slice layout constants for Chelsio T4/T5/T6 virtual functions.

- Establishes VF base-address windows for SGE, MPS, PL, mailbox data, and CIM, with overall VF register map bounds.
- `T4VF_MOD_MAP(...)` expands to enum constants describing how PF modules are projected into VF address space.
- Important per-module register offsets include `SGE_VF_KDOORBELL`, `SGE_VF_GTS`, `PL_VF_WHOAMI`, and mailbox control/status offsets.
- Enforces a compile-time ABI assumption that `T4VF_MBDATA_BASE_ADDR` matches `CIM_PF_MAILBOX_DATA_A`.
- Mailbox data sizing is encoded by `NUM_CIM_VF_MAILBOX_DATA_INSTANCES`, `T4VF_MBDATA_FIRST`, and `T4VF_MBDATA_LAST`.
- Integration role: consumed by low-level mailbox and queue-doorbell code in `t4vf_hw.c` and `sge.c`.
- Risks are almost entirely ABI/regmap related: wrong offsets would break register accesses silently and could be chip-generation sensitive (`T6VF_MBDATA_BASE_ADDR` differs).
- Study notes: treat this as the VF hardware address-space contract rather than logic; it matters when tracing register reads/writes.
