# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/mad.h

Source group: `group-001982-b45305ce3a06`
Grouped report: `Docs/researches/groups/group-001982-b45305ce3a06_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/mad.h`
- Purpose: HFI1-local definitions for OPA MAD processing: trap constants, notice payload layouts, congestion-control data structures, PMA helpers, buffer-control layouts, and attribute-modifier macros.
- Important symbols/configuration:
  - OPA trap IDs (`OPA_TRAP_*`) and trap-144 change flags.
  - `struct opa_mad_notice_attr`, which overlays trap payload variants for multiple notice types.
  - Congestion-control types: `struct opa_hfi1_cong_log`, `struct opa_congestion_setting_attr`, `struct ib_cc_table_attr`, `struct cc_state`.
  - Attribute-modifier extraction macros `OPA_AM_*` used heavily by `mad.c`.
  - Counter conversion helpers `get_link_speed()` and `convert_xmit_counter()`.
- Dependencies: includes RDMA OPA/IB headers and `opa_compat.h`; paired tightly with implementations in `mad.c`.
- Integration role: provides the binary-layout contract and helper macros for MAD parsing/formatting. Many structures here are effectively ABI-facing because they describe wire payloads.
- Risks:
  - Duplicate macro blocks exist (`OPA_MAX_PREEMPT_CAP`, `OPA_VLARB_*` repeated), which is harmless if values stay identical but is maintenance debt.
  - `OPA_AM_CI_ADDR_SMASK` and `OPA_AM_CI_LEN_SMASK` use `OPA_CI_ADDR_SHIFT` / `OPA_CI_LEN_SHIFT` names that are not defined in this header; correctness depends on external definitions.
  - Packed layouts must stay exactly aligned with protocol expectations.
- Study notes: when reading `mad.c`, keep this header open; most opaque structs and modifier macros originate here.
