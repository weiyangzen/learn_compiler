# Chunk Research: chunk_e8a953e6a1e8_0002

Source path: `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`  
Line range: 7602-7916

## Scope

This chunk is the final registration/configuration slice of the GFX9 AMDGPU implementation. It defines operation tables for compute and KIQ rings, installs ring/IRQ/RLC/GDS function pointers and static device parameters, exposes CU active-bitmap discovery helpers, and exports the `gfx_v9_0_ip_block` descriptor.

The actual command emission, interrupt processing, reset, RLC, and IP lifecycle implementations are outside this range; this chunk mainly binds those callbacks into `struct amdgpu_device` state and computes a few static hardware capability values.

## APIs and Entry Points

- `gfx_v9_0_ring_funcs_compute`: `static const struct amdgpu_ring_funcs` for normal compute rings.
  - Identifies rings as `AMDGPU_RING_TYPE_COMPUTE`.
  - Uses compute read/write-pointer helpers.
  - Advertises 64-bit pointers and a `PACKET3_NOP` no-op packet.
  - Supplies emit sizes and callbacks for IBs, fences, pipeline sync, VM flush, GDS switch, HDP flush, register operations, memory sync, wave limit, KCQ reset, cleaner shader, and begin/end use hooks.
- `gfx_v9_0_ring_funcs_kiq`: `static const struct amdgpu_ring_funcs` for the kernel interface queue.
  - Identifies the ring as `AMDGPU_RING_TYPE_KIQ`.
  - Shares compute pointer helpers and basic register/HDP callbacks.
  - Uses the KIQ fence emitter and generic `amdgpu_ring_insert_nop`.
  - Does not provide normal IB, VM flush, pipeline sync, reset, cleaner shader, or begin/end use callbacks in this table.
- `gfx_v9_0_set_ring_funcs(struct amdgpu_device *adev)`: installs ring function tables into `adev->gfx.kiq[0].ring`, each enabled gfx ring, optional software gfx rings for MCBP, and each enabled compute ring.
- IRQ source function tables:
  - `gfx_v9_0_eop_irq_funcs`: EOP set/process callbacks.
  - `gfx_v9_0_priv_reg_irq_funcs`: privileged-register fault set/process callbacks.
  - `gfx_v9_0_bad_op_irq_funcs`: bad-opcode fault set/process callbacks.
  - `gfx_v9_0_priv_inst_irq_funcs`: privileged-instruction fault set/process callbacks.
  - `gfx_v9_0_cp_ecc_error_irq_funcs`: CP ECC-error set callback plus common `amdgpu_gfx_cp_ecc_error_irq` processor.
- `gfx_v9_0_set_irq_funcs(struct amdgpu_device *adev)`: fills the relevant `adev->gfx.*_irq` sources with `num_types` and function-table pointers.
- `gfx_v9_0_set_rlc_funcs(struct amdgpu_device *adev)`: selects `gfx_v9_0_rlc_funcs` for supported GC 9.x IP versions.
- `gfx_v9_0_set_gds_init(struct amdgpu_device *adev)`: initializes `adev->gds` sizes and compute wave limits based on GC IP version and Raven APU flags.
- `gfx_v9_0_set_user_cu_inactive_bitmap(struct amdgpu_device *adev, u32 bitmap)`: writes a user CU-disable bitmap to `mmGC_USER_SHADER_ARRAY_CONFIG` after shifting/masking it into the inactive-CU field. A zero bitmap is a no-op.
- `gfx_v9_0_get_cu_active_bitmap(struct amdgpu_device *adev)`: reads hardware and user inactive-CU masks, combines them, converts inactive bits to active bits, and limits the result to `max_cu_per_sh`.
- `gfx_v9_0_get_cu_info(struct amdgpu_device *adev, struct amdgpu_cu_info *cu_info)`: enumerates active CUs per shader engine/shader array, fills CU bitmap fields, counts total active CUs, builds `ao_cu_mask`, and records `NUM_SIMD_PER_CU`.
- `gfx_v9_0_ip_block`: exported `const struct amdgpu_ip_block_version` for the GFX IP block with type `AMD_IP_BLOCK_TYPE_GFX`, version `9.0.0`, and `gfx_v9_0_ip_funcs`.

## Control Flow

Ring function installation:

1. `gfx_v9_0_early_init()` in an earlier chunk sets `adev->gfx.num_gfx_rings`, `adev->gfx.num_compute_rings`, and related GFX state.
2. It calls `gfx_v9_0_set_ring_funcs()`.
3. The KIQ ring always receives `gfx_v9_0_ring_funcs_kiq`.
4. Each configured hardware gfx ring receives `gfx_v9_0_ring_funcs_gfx`, defined just before this range.
5. If MCBP is enabled and at least one gfx ring exists, each software gfx ring receives `gfx_v9_0_sw_ring_funcs_gfx`, also defined before this range.
6. Each configured compute ring receives `gfx_v9_0_ring_funcs_compute`.

IRQ setup flow:

1. `gfx_v9_0_set_irq_funcs()` is called during early init.
2. It assigns the CP EOP IRQ source `AMDGPU_CP_IRQ_LAST` types, reflecting the many gfx/compute EOP interrupt type IDs handled by the earlier EOP dispatcher.
3. Privileged-register, bad-opcode, and privileged-instruction fault sources each expose one type.
4. CP ECC exposes two types, documented inline as C5 ECC error and C9 FUE error.
5. Later IRQ registration/enable paths call each source's `.set` callback to program registers and `.process` callback when IV entries arrive.

RLC/GDS setup flow:

1. `gfx_v9_0_set_rlc_funcs()` switches on `amdgpu_ip_version(adev, GC_HWIP, 0)`.
2. Recognized GFX9 versions assign `adev->gfx.rlc.funcs = &gfx_v9_0_rlc_funcs`.
3. Unknown versions leave the RLC function pointer unchanged.
4. `gfx_v9_0_set_gds_init()` performs two independent version switches:
   - The first sets `adev->gds.gds_size`.
   - The second sets `adev->gds.gds_compute_max_wave_id`.
5. It then assigns common `gws_size = 64` and `oa_size = 16` for all versions.

CU information discovery:

1. `gfx_v9_0_get_cu_info()` validates `adev` and `cu_info`.
2. It rejects layouts where `max_shader_engines * max_sh_per_se > 16`, because the destination bitmap arrays are fixed at 4x4 compatibility storage.
3. It obtains per-SE/SH disable masks through `amdgpu_gfx_parse_disable_cu()`.
4. Under `adev->grbm_idx_mutex`, it iterates all shader engines and shader arrays.
5. For each SE/SH, it selects the target instance with `amdgpu_gfx_select_se_sh()`.
6. It applies any requested user inactive-CU mask through `gfx_v9_0_set_user_cu_inactive_bitmap()`.
7. It reads the active CU bitmap with `gfx_v9_0_get_cu_active_bitmap()`.
8. It stores the bitmap into `cu_info->bitmap[0][i % 4][j + i / 4]`, remapping 8x1 Arcturus-style layouts into the legacy 4x4 representation.
9. It counts active bits up to `max_cu_per_sh`, builds an always-on bitmap, accumulates `active_cu_number`, and contributes to `ao_cu_mask` only for `i < 2 && j < 2`.
10. After enumeration, it restores broadcast SE/SH selection with all-ones selectors and releases the mutex.
11. It publishes total CU count, always-on CU mask, and SIMD-per-CU count in `cu_info`.

## State and Data

Device state written in this chunk:

- `adev->gfx.kiq[0].ring.funcs`: KIQ ring operation table.
- `adev->gfx.gfx_ring[i].funcs`: hardware graphics ring operation table.
- `adev->gfx.sw_gfx_ring[i].funcs`: software graphics ring operation table, only when `adev->gfx.mcbp` and gfx rings are present.
- `adev->gfx.compute_ring[i].funcs`: compute ring operation table.
- `adev->gfx.eop_irq`, `priv_reg_irq`, `bad_op_irq`, `priv_inst_irq`, and `cp_ecc_error_irq`: IRQ type counts and callback tables.
- `adev->gfx.rlc.funcs`: RLC callback table for recognized GC 9.x versions.
- `adev->gds.gds_size`, `gds_compute_max_wave_id`, `gws_size`, and `oa_size`: GDS/GWS/OA capability values.
- `mmGC_USER_SHADER_ARRAY_CONFIG`: hardware register written by `gfx_v9_0_set_user_cu_inactive_bitmap()` when a nonzero disable bitmap is present.
- `cu_info->bitmap`, `cu_info->ao_cu_bitmap`, `cu_info->number`, `cu_info->ao_cu_mask`, and `cu_info->simd_per_cu`: CU topology/capability result fields.

Important static data created here:

- Two `struct amdgpu_ring_funcs` instances for compute and KIQ rings.
- Five `struct amdgpu_irq_src_funcs` instances for CP/GFX interrupt sources.
- The public `gfx_v9_0_ip_block` descriptor.

Hardware/IP version policy visible here:

- GDS sizes:
  - `9.0.1`, `9.2.1`, `9.4.0`: `0x10000`.
  - `9.2.2`, `9.1.0`, `9.4.1`: `0x1000`.
  - `9.4.2`: `0`, because Aldebaran removed GDS internal memory and only supports GWS-style kernel opcodes.
  - default: `0x10000`.
- GDS compute max wave IDs:
  - `9.0.1`, `9.4.0`: `0x7ff`.
  - `9.2.1`: `0x27f`.
  - `9.2.2`, `9.1.0`: Raven2 uses `0x77`; Raven1/default Raven uses `0x15f`.
  - `9.4.1`: `0xfff`.
  - `9.4.2`: `0`.
  - default: `0x7ff`.

## Dependencies

AMDGPU framework types and interfaces:

- `struct amdgpu_device`, especially `adev->gfx`, `adev->gds`, `adev->apu_flags`, `adev->gfx.config`, and `adev->grbm_idx_mutex`.
- `struct amdgpu_ring_funcs` from the ring framework; this chunk fills its operation callback slots and emit-size fields.
- `struct amdgpu_irq_src_funcs` and `struct amdgpu_irq_src`; this chunk supplies IRQ callback tables.
- `struct amdgpu_cu_info`; this chunk fills its fixed-size bitmap and count fields.
- `struct amdgpu_ip_block_version`; `gfx_v9_0_ip_block` is consumed by the IP block registration/lifecycle layer.

Register and hardware helper dependencies:

- `PACKET3()` and `PACKET3_NOP` for ring no-op packets.
- `SOC15_FLUSH_GPU_TLB_NUM_WREG` and `SOC15_FLUSH_GPU_TLB_NUM_REG_WAIT` for ring frame-size budgeting.
- `RREG32_SOC15()`, `WREG32_SOC15()`, `mmCC_GC_SHADER_ARRAY_CONFIG`, `mmGC_USER_SHADER_ARRAY_CONFIG`, and the `*_INACTIVE_CUS_*` masks/shifts for CU active/inactive bitmap handling.
- `amdgpu_ip_version()`, `GC_HWIP`, and `IP_VERSION()` for ASIC/IP routing.
- `amdgpu_gfx_create_bitmask()`, `amdgpu_gfx_parse_disable_cu()`, and `amdgpu_gfx_select_se_sh()` for CU topology discovery.
- `mutex_lock()`/`mutex_unlock()` around GRBM index selection.

Internal callbacks referenced but defined outside this range:

- Compute/KIQ ring callbacks: `gfx_v9_0_ring_get_rptr_compute`, `gfx_v9_0_ring_get_wptr_compute`, `gfx_v9_0_ring_set_wptr_compute`, `gfx_v9_0_ring_emit_ib_compute`, `gfx_v9_0_ring_emit_fence`, `gfx_v9_0_ring_emit_fence_kiq`, `gfx_v9_0_ring_emit_pipeline_sync`, `gfx_v9_0_ring_emit_vm_flush`, `gfx_v9_0_ring_emit_gds_switch`, `gfx_v9_0_ring_emit_hdp_flush`, `gfx_v9_0_ring_test_ring`, `gfx_v9_0_ring_test_ib`, `gfx_v9_ring_insert_nop`, `gfx_v9_0_ring_emit_wreg`, `gfx_v9_0_ring_emit_rreg`, `gfx_v9_0_ring_emit_reg_wait`, `gfx_v9_0_ring_emit_reg_write_reg_wait`, `gfx_v9_0_emit_mem_sync`, `gfx_v9_0_emit_wave_limit`, `gfx_v9_0_reset_kcq`, `gfx_v9_0_ring_emit_cleaner_shader`, `gfx_v9_0_ring_begin_use_compute`, and `gfx_v9_0_ring_end_use_compute`.
- Generic ring helpers: `amdgpu_ring_generic_pad_ib` and `amdgpu_ring_insert_nop`.
- Graphics ring tables: `gfx_v9_0_ring_funcs_gfx` and `gfx_v9_0_sw_ring_funcs_gfx`, defined immediately before the requested range.
- IRQ callbacks: `gfx_v9_0_set_eop_interrupt_state`, `gfx_v9_0_eop_irq`, `gfx_v9_0_set_priv_reg_fault_state`, `gfx_v9_0_priv_reg_irq`, `gfx_v9_0_set_bad_op_fault_state`, `gfx_v9_0_bad_op_irq`, `gfx_v9_0_set_priv_inst_fault_state`, `gfx_v9_0_priv_inst_irq`, `gfx_v9_0_set_cp_ecc_error_state`, and `amdgpu_gfx_cp_ecc_error_irq`.
- `gfx_v9_0_rlc_funcs`, defined earlier in this file.
- `gfx_v9_0_ip_funcs`, defined earlier and referenced by the exported IP block descriptor.

## Risks and Edge Cases

- `gfx_v9_0_set_ring_funcs()` assumes `adev->gfx.num_gfx_rings`, `num_compute_rings`, and ring arrays were already initialized and bounded by earlier setup. It performs no local range checking.
- The compute ring `emit_frame_size` is hand-maintained as a sum of callback packet sizes. If any referenced emitter changes its command length without updating this constant, command submission can under-reserve ring space.
- The KIQ ring table advertises `emit_ib_size = 7` but does not set `.emit_ib`; correctness depends on generic KIQ paths not trying to submit IBs through this table or using separate KIQ PM4 operations.
- `gfx_v9_0_set_rlc_funcs()` silently leaves `adev->gfx.rlc.funcs` unchanged for unknown IP versions. If a new GC 9.x variant needs RLC operations but is omitted from the switch, later RLC callers may hit a null or stale function table.
- GDS policy is hard-coded by IP version. Unknown devices fall back to large Vega-like defaults, which may be wrong for future or unusual GFX9 derivatives.
- `gfx_v9_0_set_user_cu_inactive_bitmap()` returns without writing when `bitmap == 0`. During `gfx_v9_0_get_cu_info()`, that means a previously written `GC_USER_SHADER_ARRAY_CONFIG` value is not explicitly cleared for SE/SH entries whose parsed disable mask is zero. Correctness depends on reset/default register state or on selection/register semantics outside this chunk.
- `gfx_v9_0_get_cu_info()` rejects SE/SH products above 16, matching the fixed 4x4 arrays, but it does not separately validate that `j + i / 4` remains under 4. Current GFX9 layouts called out in the comments fit; future wider layouts would need review.
- `ao_cu_mask` only accumulates `i < 2 && j < 2`. Larger layouts still populate `ao_cu_bitmap`, but the compact mask intentionally covers only the legacy subset.
- CU active bit counting loops over `max_cu_per_sh` with a `u32 mask`; values above 32 would overflow the mask. Current hardware assumptions keep this within range, but the function does not enforce it locally.
- The GRBM SE/SH selector is restored after the loop, but there is no local unwind path between `mutex_lock()` and restore. The current in-loop helpers used here do not return errors, so this is acceptable for the visible code.
- IRQ `num_types` values must match the ranges expected by the IRQ core and the earlier set/process callbacks. A mismatch could expose unsupported type IDs or hide valid ones.

## Unresolved Cross-Chunk References

- The exact lifecycle that calls `gfx_v9_0_set_ring_funcs()`, `gfx_v9_0_set_irq_funcs()`, `gfx_v9_0_set_gds_init()`, and `gfx_v9_0_set_rlc_funcs()` is in `gfx_v9_0_early_init()` earlier in the file.
- The actual command streams emitted by all ring callbacks are defined earlier and determine whether the hand-coded `emit_frame_size` and `emit_ib_size` constants are correct.
- KIQ PM4 behavior is configured by `gfx_v9_0_set_kiq_pm4_funcs()` and `gfx_v9_0_kiq_pm4_funcs` earlier in the file; this chunk only binds the KIQ ring callback table.
- The graphics ring and software graphics ring function tables are immediately before this range, so complete ring behavior requires merging with the prior chunk.
- IRQ set/process semantics are defined earlier around the EOP, privileged fault, bad-op, privileged instruction, and CP ECC handlers.
- `gfx_v9_0_rlc_funcs` and the RLC safe-mode/register-access implementation live earlier and determine what setting `adev->gfx.rlc.funcs` enables.
- CU topology inputs such as `adev->gfx.config.max_shader_engines`, `max_sh_per_se`, `max_cu_per_sh`, and parsed disable masks are initialized outside this chunk.
- Consumers of `gfx_v9_0_ip_block` and `gfx_v9_0_ip_funcs` are outside this line range in the AMDGPU IP block framework and earlier file definitions.
