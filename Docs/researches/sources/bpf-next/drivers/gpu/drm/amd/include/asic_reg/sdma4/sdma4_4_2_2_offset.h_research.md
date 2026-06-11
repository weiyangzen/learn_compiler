# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_offset.h

Source group: `group-001536-b9cfa2569926`
Grouped report: `Docs/researches/groups/group-001536-b9cfa2569926_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_offset.h`

Auto-generated-style register offset header for AMD SDMA4 version `4.4.2.2`. It defines symbolic MMIO register offsets for the `sdma4_sdma4dec` address block, with a documented base address of `0x7a000`, and pairs each register offset macro with a `*_BASE_IDX` macro, almost always set to `1`.

Important symbols/configuration:
- Global/control registers appear first: `mmSDMA4_UCODE_ADDR/DATA`, `mmSDMA4_VM_*`, `mmSDMA4_CNTL`, `mmSDMA4_STATUS*`, `mmSDMA4_POWER_CNTL`, `mmSDMA4_CHICKEN_BITS`, `mmSDMA4_GB_ADDR_CONFIG`, `mmSDMA4_UTCL1_*`, `mmSDMA4_PERF*`, `mmSDMA4_GPU_IOV_VIOLATION_LOG*`.
- Queue/context families are laid out in repeated blocks:
  - `GFX_*` at roughly `0x0080+`
  - `PAGE_*` at `0x00d8+`
  - `RLC0_*` through `RLC7_*` in successive ranges
- Each queue block exposes the same control surface: ring buffer (`*_RB_*`), indirect buffer (`*_IB_*`), doorbells (`*_DOORBELL*`), status/watermark, CSA addresses, preemption, AQL control, minor pointer updates, and `MIDCMD` payload/control registers.

Dependencies:
- Pure C preprocessor header; no functions, structs, or includes.
- Intended to be consumed by AMDGPU/DRM driver code that combines these offsets with the block base address and separate bitfield/mask headers.

Integration role:
- Serves as the hardware register map for this SDMA IP revision.
- The repeated naming convention lets common driver code program multiple engines/queues by selecting the right macro family for GFX, PAGE, or RLC contexts.

Risks:
- ABI/hardware-facing data: any incorrect macro value would misprogram MMIO registers.
- Very repetitive layout makes copy/paste or generation drift hard to notice in review.
- `*_BASE_IDX` semantics are not explained here; callers must already know how index `1` is used in the surrounding register access framework.

Study notes:
- Read this as a layout map, not logic.
- The most useful pattern is the repeated queue template: once `GFX_*` is understood, `PAGE_*` and `RLCn_*` are the same control model at different offsets.
- For actual behavior, this file must be paired with the corresponding register bitfield definitions and the driver code that writes these offsets.
