# Research: sources/bpf-next/drivers/hv/mshv.h

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/mshv.h`
Purpose: small shared header for Microsoft Hyper-V root/VMM helpers.

Important symbols/configuration: `mshv_field_nonzero()` is a validation macro for checking reserved fields are zeroed using `memchr_inv`; exported helper prototypes are `hv_call_get_vp_registers()`, `hv_call_set_vp_registers()`, and `hv_call_get_partition_property()`.

Dependencies/integration: depends on `hyperv/hvhdk.h` types such as `union hv_input_vtl` and `struct hv_register_assoc`. Used by multiple `mshv_*` compilation units for common hypercall helpers and user-ABI validation.

Risks: `mshv_field_nonzero()` assumes bytewise-zero is the only valid encoding for reserved fields, which is appropriate for ABI policing but must match userspace contracts.

Study notes: this file is intentionally minimal; most driver-wide state lives in `mshv_root.h`.
