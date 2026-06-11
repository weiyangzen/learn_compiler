## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This chunk is a partial slice of an AMD GPU graphics-core register bitfield mask header for `gc_11_0_3`. It contains only preprocessor constants: `*_SHIFT` and `*_MASK` macros used to encode, decode, or test fields in memory-mapped hardware registers. The chunk starts mid-definition and ends mid-line, so file guards, includes, and surrounding register definitions are not visible here.

Important register groups visible include:

- `CP_*`: command processor/debug/DMA/EOP/fence/scratch/semaphore/indirect-buffer fields, including address low/high splits, cache policy bits, VMID, privilege, raw wait, write-confirm, and completion/status fields.
- `SPI_*`: shader processor/debug/resource reservation fields, including wave stalls, trap config, per-CU resource reservation, queue/type masks, shader resource limits, and context-save busy status.
- `DIDT_*`, `GC_EDC_*`, `GC_THROTTLE_*`, `PCC_*`, `PWRBRK_*`: droop/thermal/power throttling, EDC control, stall patterns, hysteresis, counters, overflow, and performance counter fields.
- `TCP_*`: texture/cache processor invalidate, busy status, cache controls, clock/power gating controls, and credit sizing.
- `UTCL1_*`, `GCR_*`, `PMM_*`: address translation/cache/request control, target disable, invalidation/shootdown status, credits, fault/permission controls.
- `GC_CAC_*`, `SE_CAC_*`: chip/activity counter controls, aggregate counters, indirect index/data registers, per-block weight tables, and graphics-clock cycle counters.
- `GDS_*`: global data share enhancement and restore context fields.

The file has no functions, types, or runtime logic. Its “configuration” is the hardware ABI itself: each macro fixes a bit offset and mask for a specific register field. Consumers are expected to combine these constants with register read/write helpers elsewhere, usually by shifting values into masked fields or extracting masked fields after register reads.

Dependencies are implicit rather than textual in this chunk. The macros depend on register names and layouts matching the `gc_11_0_3` hardware specification. Integration likely occurs through AMDGPU driver code that includes this generated header alongside address headers for the same IP block; this chunk itself does not show include relationships.

Risks are mostly ABI and maintenance risks. A wrong mask or shift can program the wrong hardware bit, corrupt addresses, disable security checks, alter cache coherency, break queue/DMA behavior, or misread status. Many fields are privileged or power-management-sensitive, such as `RCIU_SECURE_CHECK_DISABLE`, `TMZ`, `PRIVILEGE`, EDC/throttle controls, and clock-gating disables. Address fields often require alignment, visible from low-address shifts such as `0x2`, `0x3`, or `0x5`; callers must not pass unaligned addresses without masking/validation.

Study notes: treat this as generated register metadata, not hand-authored logic. Learn the naming convention first: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the occupied bits. Full-width fields use `0xFFFFFFFFL`; split 64-bit values commonly appear as `_LO` plus `_HI` with `_HI` often limited to `0x0000FFFFL`. Repeated families, such as `SPI_RESOURCE_RESERVE_CU_0` through `_15` or CAC weight registers, indicate per-CU or per-signal replicated hardware layout.
