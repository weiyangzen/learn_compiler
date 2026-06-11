# Research: sources/bpf-next/drivers/soc/qcom/ocmem.c

Source group: `group-003291-701ffe27742e`
Grouped report: `Docs/researches/groups/group-003291-701ffe27742e_research.md`

## `sources/bpf-next/drivers/soc/qcom/ocmem.c`
- OCMEM allocator/manager for Snapdragon on-chip SRAM, currently implemented only for the graphics client. It configures region mode/macro power state and optionally delegates lock/unlock to secure SCM services.
- Important symbols: `struct ocmem`, `struct ocmem_region`, `of_get_ocmem()`, `ocmem_allocate()`, `ocmem_free()`, `update_ocmem()`, `update_range()`, `ocmem_dev_probe()`. Hardware state is modeled as per-region thin/wide mode plus per-macro power/clock state.
- Dependencies/integration: DT `"sram"` phandle lookup for consumers, memory/ctrl resources on the provider, optional core/iface clocks, and Qualcomm SCM helpers (`qcom_scm_ocmem_lock*`, `qcom_scm_restore_sec_cfg*`). Consumers get an `ocmem *` via `of_get_ocmem()` and then allocate/free `struct ocmem_buf`.
- Allocation policy is deliberately minimal: only `OCMEM_GRAPHICS` is accepted, only one active allocation per client bit is allowed, and the returned buffer always starts at offset 0. The real value is hardware-state programming around that reservation.
- Risks/study notes: this is not a general allocator despite the abstraction; no free-list/placement logic exists, so “allocate” means “claim the front of OCMEM for graphics.” `device_address()` warns for non-graphics clients and currently maps graphics to offset, not raw physical address. Concurrency is coarse via `active_allocations`; multi-client expansion would need substantial redesign.
