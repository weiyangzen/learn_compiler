# Research: sources/bpf-next/include/soc/qcom/ocmem.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/qcom/ocmem.h`
- Purpose: API for Qualcomm OCMEM allocator, exposing client IDs and allocated buffer metadata.
- Important symbols: `enum ocmem_client`, opaque `struct ocmem`, `struct ocmem_buf`, and APIs `of_get_ocmem`, `ocmem_allocate`, `ocmem_free`.
- Dependencies: `<linux/device.h>`, `<linux/err.h>`, and config gating on `CONFIG_QCOM_OCMEM`.
- Integration role: lets device drivers request on-chip memory for performance/power-sensitive blocks while degrading cleanly to stubs when the feature is absent.
- Risks: current comment explicitly says multi-client allocation is not yet clever enough, so consumer assumptions about arbitration are unsafe. Disabled-config stubs return `ERR_PTR(-ENODEV)`.
- Study notes: only `OCMEM_GRAPHICS` is currently defined; the API shape suggests broader use, but the comment warns against overgeneralizing.
