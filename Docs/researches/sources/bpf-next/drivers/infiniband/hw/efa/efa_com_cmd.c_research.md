# Research: sources/bpf-next/drivers/infiniband/hw/efa/efa_com_cmd.c

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/efa/efa_com_cmd.c`
This is the EFA admin-command shim: each exported function fills an admin queue request struct, submits it through `efa_com_cmd_exec()`, and translates firmware responses into driver-local result structs. The main surface area is QP/CQ/MR/AH lifecycle, feature get/set (`efa_com_get_feature_ex()`, `efa_com_set_feature_ex()`), device discovery (`efa_com_get_device_attr()`), and stats fetch (`efa_com_get_stats()`), all built on `edev->aq` plus `EFA_SET`/`EFA_GET` bitfield helpers. Integration-wise it is the narrow waist between higher-level verbs/probe code and the firmware ABI; main risks are thin local validation, ABI-sensitive field packing/flag setting, `efa_com_create_cq()` reporting `actual_depth` from the request instead of the completion, and `efa_com_get_stats()` having no default case for unknown `type`, so study this file together with the admin struct definitions it writes.
