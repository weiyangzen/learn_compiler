## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_packet.h`
- Purpose: central VC4/V3D packet ABI header for command list opcodes, fixed packet sizes, tile-buffer/load-store flags, render/bin config bits, and texture descriptor field layouts.
- Important symbols/deps: `enum vc4_packet`, all `VC4_PACKET_*_SIZE` constants, load/store macros, render/bin config macros, `enum vc4_texture_data_type`, `VC4_TEX_P*_*`; depends on [vc4_regs.h] bitfield helpers via `VC4_MASK`, `VC4_GET_FIELD`, `VC4_SET_FIELD`, plus `BIT()`.
- Risks/study notes: the duplicated `VC4_LOADSTORE_FULL_RES_*` block is visible copy/paste debt; these constants are ABI-critical because validator/generator code hardcodes them and packet-size mismatches would corrupt command streams.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_perfmon.c`
- Purpose: per-file lifecycle and ioctl handling for VC4 V3D performance monitors, limited to hardware generations `<= VC4_GEN_4`.
- Important symbols/deps: `vc4_perfmon_get/put` refcount objects, `vc4_perfmon_start/stop` program `V3D_PCTRS/PCTRC/PCTRE`, `vc4_perfmon_find` uses `xarray`, and the create/destroy/get-values ioctls validate event IDs and marshal user buffers with `copy_to_user()`.
- Risks/study notes: only one `vc4->active_perfmon` can exist at a time; counter values are accumulated only when `vc4_perfmon_stop(..., capture=true)` runs, so `GET_VALUES` does not itself latch hardware and can report stale values if callers misunderstand the sequencing.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_plane.c`
- Purpose: main HVS plane implementation, turning DRM atomic plane state into VC4/HVS display lists across HVS gen4/gen5/gen6 variants, including clipping, scaling, colorspace conversion, bandwidth/load estimation, and temporary-memory allocation.
- Important symbols/deps: `hvs_formats[]` maps DRM fourcc to HVS format/order; `vc4_plane_setup_clipping_and_scaling()`, `vc4_plane_mode_set()`, `vc6_plane_mode_set()`, `vc4_plane_allocate_lbm()`, `vc6_plane_allocate_upm()`, async update helpers, and `vc4_plane_init()` are the main integration points; heavily depends on DRM atomic helpers, DMA framebuffer helpers, and `vc4_regs.h` scaler bitfields.
- Risks/study notes: `vc4_dlist_counter_increment()` can fail allocation and return without growing `dlist`, yet `vc4_dlist_write()` still writes `dlist[idx]`; `vc4_plane_atomic_async_update()` only patches `ptr0_offset[0]`, suspicious for gen6 where plane pointers span multiple words; `vc4_lbm_channel_size()` increments `channels_scaled` using `channel` instead of loop index, which is worth auditing as a likely logic bug.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_qpu_defines.h`
- Purpose: declarative encoding header for VC4 QPU instructions, operands, signals, muxes, conditions, pack/unpack modes, and 64-bit instruction bit positions.
- Important symbols/deps: enums `qpu_op_add`, `qpu_op_mul`, `qpu_raddr`, `qpu_waddr`, `qpu_sig_bits`, `qpu_mux`, `qpu_cond`, pack/unpack enums, plus `QPU_MASK`, `QPU_GET_FIELD`, and all `*_SHIFT`/`*_MASK` definitions used by assemblers/disassemblers.
- Risks/study notes: there are no safety helpers here beyond field extraction; consumers must understand mutually exclusive encoding modes such as ALU vs branch, `QPU_PM` changing pack semantics, and small-immediate vs `raddr_b`.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_regs.h`
- Purpose: master register/bitfield catalog for V3D, HVS/scaler, PV, HDMI, TXP-adjacent blocks, plus common field helper macros shared across the driver.
- Important symbols/deps: `VC4_SET_FIELD`/`VC4_GET_FIELD` wrap Linux bitfield helpers; V3D register offsets feed perfmon/v3d/render code; HVS pixel-format/order enums and `SCALER_*`/`SCALER6_*` fields drive plane display-list generation; some macros select gen6 C vs D register layouts dynamically.
- Risks/study notes: macros such as `VC6_SET_FIELD`, `VC6_GET_FIELD`, `SCALER6(x)`, and `SCALER6_DISPX_*` implicitly require an in-scope `hvs`, so they are context-sensitive rather than pure constants; duplicated `SCALER6D_DISP0_*` defines indicate copy/paste churn in a file that acts as the hardware contract for most vc4 code.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_render_cl.c`
- Purpose: kernel-side render command list generator for tile load/store, optional bin-sublist dispatch, and EOF sequencing, replacing user-supplied RCL validation with a constrained builder.
- Important symbols/deps: `struct vc4_rcl_setup`, raw writers `rcl_u8/u16/u32`, `emit_tile()`, `vc4_create_rcl_bo()`, surface setup helpers, and `vc4_get_rcl()`; depends on `vc4_packet.h` packet opcodes/sizes and validator utilities like `vc4_use_bo()` and `vc4_check_tex_size()`.
- Risks/study notes: the precomputed `size`/`loop_body_size` accounting must stay exactly aligned with `emit_tile()` and clear/setup paths because BO writes are unchecked pointer bumps until the final `BUG_ON`; full-res/MSAA handling is subtle and directly affects which BOs are treated as render targets.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_trace.h`
- Purpose: defines vc4 tracepoints for job wait/submit and CL completion events.
- Important symbols/deps: `TRACE_EVENT` declarations for `vc4_wait_for_seqno_begin/end`, `vc4_submit_cl_ioctl`, `vc4_submit_cl`, `vc4_bcl_end_irq`, and `vc4_rcl_end_irq`; payloads record device index, seqno, CL sizes, and queue addresses.
- Risks/study notes: instrumentation is intentionally lightweight, so it is good for correlating seqnos and queue endpoints but does not expose richer render state or BO information.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_trace_points.c`
- Purpose: single translation unit that instantiates the tracepoints declared in `vc4_trace.h`.
- Important symbols/deps: `CREATE_TRACE_POINTS` before including `vc4_trace.h`; guarded by `#ifndef __CHECKER__` to avoid sparse/checker issues.
- Risks/study notes: tiny but build-sensitive; duplicating this pattern elsewhere would create duplicate tracepoint symbol definitions.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_txp.c`
- Purpose: TXP/MOP/MOPLET writeback implementation, modeled as a VC4 CRTC with a virtual encoder and DRM writeback connector.
- Important symbols/deps: TXP register definitions, `drm_fmts[]` to `txp_fmts[]` mapping, connector `atomic_check/commit`, encoder disable path, IRQ completion handler, SoC-specific `vc4_txp_data` tables, and component bind/probe plumbing; depends on DRM writeback, DMA fb helpers, and vc4 HVS/CRTC helpers.
- Risks/study notes: writeback validation is strict (framebuffer must match mode dimensions and have 16-byte-aligned pitch); disable polls `TXP_BUSY` for up to 1s after `TXP_ABORT`; per-SoC quirks like `supports_40bit_addresses` and `size_minus_one` materially change register programming.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_v3d.c`
- Purpose: binds the V3D block, manages runtime PM, IRQ/debugfs exposure, and owns the shared tile-binning memory allocator used by VC4 job submission.
- Important symbols/deps: `vc4_v3d_pm_get/put`, `vc4_v3d_get_bin_slot()`, `bin_bo_alloc()`, `vc4_v3d_bin_bo_get/put()`, runtime suspend/resume callbacks, and component bind/unbind; uses `vc4_regs.h` V3D registers and vc4 job/seqno infrastructure.
- Risks/study notes: `bin_bo_alloc()` loops until a 16MB BO fits within one 256MB address window, reflecting a hardware addressing constraint; bin-slot exhaustion waits on the last render job’s seqno, so allocator pressure directly feeds into submit latency and reset/PM correctness.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_validate.c`
- Purpose: security-critical validator and relocator for user-submitted bin CLs, shader records, uniforms, textures, and BO references on VC4 gen `<= 4`.
- Important symbols/deps: tiling/size helpers (`utile_width`, `utile_height`, `size_is_lt`, `vc4_check_tex_size`), packet validators (`validate_*` and `cmd_info[]`), `vc4_validate_bin_cl()`, texture relocation `reloc_tex()`, and shader-record relocation/validation via `validate_gl_shader_rec()` and `vc4_validate_shader_recs()`.
- Risks/study notes: this is whitelist-based validation, so adding new packet types requires updating both packet metadata and per-packet validation logic; correctness is security-sensitive because missed bounds or relocation checks would let the GPU DMA outside authorized GEM BOs.
