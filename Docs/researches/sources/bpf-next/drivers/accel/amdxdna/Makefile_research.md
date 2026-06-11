# Research: sources/bpf-next/drivers/accel/amdxdna/Makefile

Source group: `group-000976-3ac0432afebe`
Grouped report: `Docs/researches/groups/group-000976-3ac0432afebe_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/Makefile`
- Purpose: object list for the `amdxdna` module.
- Important symbols/configuration: composite `amdxdna-y := ...` list including AIE2-specific pieces (`aie2_ctx.o`, `aie2_error.o`, `aie2_message.o`, etc.), generic driver plumbing, IOMMU/mailbox/PM files, and register description objects `npu1_regs.o` through `npu6_regs.o`.
- Dependencies/integration: `obj-$(CONFIG_DRM_ACCEL_AMDXDNA) = amdxdna.o` turns the list into one module/built-in object.
- Risks: file list reveals substantial internal split between firmware messaging, scheduler/context management, PM, PCI, and register-generation support; omission or reorder within linked objects could affect symbol resolution.
- Study notes: the presence of multiple `npu*_regs.o` files suggests per-generation register metadata is compiled in rather than loaded dynamically.
