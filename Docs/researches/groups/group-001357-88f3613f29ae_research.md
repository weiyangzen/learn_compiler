## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v5_0.c`
Purpose: SDMA 5.0 IP block driver for Navi10-era ASICs. It owns firmware loading, ring bring-up, IB emission, VM PTE updates, interrupt wiring, queue reset/preemption, clock-gating hooks, and debug state dumping for two SDMA instances.

Important symbols/configuration:
- `sdma_reg_list_5_0[]`: register snapshot list used by dump/print IP state paths.
- `golden_settings_*`: per-IP-version register programming tables, selected in `sdma_v5_0_init_golden_registers()`.
- `sdma_v5_0_get_reg_offset()`: central instance-aware register translation, with special handling for HYP_DEC ranges.
- `sdma_v5_0_ring_funcs`, `sdma_v5_0_buffer_funcs`, `sdma_v5_0_vm_pte_funcs`, `sdma_v5_0_ip_funcs`: integration points into generic amdgpu ring/buffer/VM/IP frameworks.
- Firmware declarations via `MODULE_FIRMWARE(...)` and firmware loading through `sdma_v5_0_init_microcode()` / `sdma_v5_0_load_microcode()`.

Dependencies:
- Core amdgpu abstractions: `amdgpu_ring`, `amdgpu_ib`, `amdgpu_irq_add_id`, VM helpers, fence helpers, sysfs reset-mask helpers.
- SoC register headers and packet encoders: `gc_10_1_0_*`, `navi10_sdma_pkt_open.h`, `soc15_common.h`, `nbio_v2_3.h`.
- Firmware structs: `sdma_firmware_header_v1_0`.

Integration role:
- `early_init` loads firmware metadata and installs ring/buffer/IRQ/MQD/VM helpers.
- `sw_init` creates per-instance rings, IRQ IDs, reset support, and IP dump storage.
- `hw_init` applies golden registers then starts engines; `hw_fini` disables context switching and halts engines.
- Ring emission helpers implement copy/fill/fence/flush/VM update packets used by TTM, schedulers, and VM management.

Risks:
- `sdma_v5_0_enable()` computes `inst_mask = GENMASK(...)` but passes `1 << inst_mask` into `sdma_v5_0_gfx_stop()`, which looks inconsistent with mask semantics and may stop the wrong instances.
- Several paths are stubs or partial: `sdma_v5_0_rlc_stop()`, `sdma_v5_0_rlc_resume()`, `sdma_v5_0_soft_reset()`, `sdma_v5_0_process_illegal_inst_irq()`.
- `sdma_v5_0_wait_for_idle()` unconditionally polls instance 0 and 1 rather than `num_instances`.
- Many SR-IOV branches bypass register writes; behavior depends heavily on virtualization mode.

Study notes:
- The core lifecycle is `early_init -> sw_init -> hw_init/start -> ring test`.
- Ring pointers are stored in bytes in hardware but exposed as dword indices in software (`>> 2`, `<< 2` conversions everywhere).
- Queue reset/preemption logic is worth reading with `sdma_v5_0_gfx_resume_instance()`, `sdma_v5_0_stop_queue()`, and `sdma_v5_0_ring_preempt_ib()` together.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v5_0.h`
Purpose: Minimal public declaration header for the SDMA 5.0 IP block.

Important symbols/configuration:
- `extern const struct amdgpu_ip_block_version sdma_v5_0_ip_block;`

Dependencies:
- Relies on downstream inclusion of amdgpu type definitions; this header itself only exposes the IP block symbol.

Integration role:
- Lets other amdgpu compilation units register or reference the SDMA 5.0 block without exposing internal helpers.

Risks:
- No local includes or compile-time guards beyond the include guard; consumers must already have the right type declarations in scope.

Study notes:
- This header is intentionally thin; almost all behavior is private to `sdma_v5_0.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c`
Purpose: SDMA 5.2 IP block driver for later RDNA2-era parts, extending the 5.0 pattern to up to four SDMA instances and newer VM/clock-gating behavior.

Important symbols/configuration:
- `sdma_v5_2_get_reg_offset()`: adds 4-instance mapping, including separate base for instances 2/3 and HYP_DEC offset multiplication.
- `sdma_v5_2_ring_set_wptr()`: includes a special direct-WPTR wakeup workaround for `IP_VERSION(5, 2, 1)`.
- `sdma_v5_2_ring_emit_vm_flush()`: emits explicit PTB update and VM invalidation packets rather than delegating to a helper.
- `sdma_v5_2_seq_to_irq_id()` / `sdma_v5_2_seq_to_trap_id()`: map logical instance numbers to per-engine IRQ source IDs.
- `sdma_v5_2_update_medium_grain_clock_gating()` and `_light_sleep()`: firmware-version-gated power features.
- `begin_use` / `end_use` ring hooks explicitly disable and re-enable GFXOFF around SDMA activity.

Dependencies:
- Same amdgpu core subsystems as 5.0, but with `gc_10_3_0_*` and extra IRQ source headers for SDMA2/3.
- Firmware still uses `sdma_firmware_header_v1_0`.
- VM invalidation depends on `ring->adev->vmhub[...]` and per-hub function tables.

Integration role:
- Registers rings, IRQs, VM PTE functions, MQD init, buffer ops, and IP lifecycle for ASICs using SDMA 5.2.
- Adds multi-instance IRQ registration and more dynamic per-instance configuration than 5.0.
- Supplies copy/fill primitives with larger limits (`1 << 30`).

Risks:
- `sdma_v5_2_wait_for_idle()` hardcodes polling of four instances, regardless of `adev->sdma.num_instances`.
- Compute/page queue IRQ handling remains `/* XXX */`.
- `sdma_v5_2_rlc_stop()` and `sdma_v5_2_rlc_resume()` are still stubs.
- GFXOFF comments mention SDMA 5.2.3, while the WPTR direct-write workaround is keyed on `IP_VERSION(5, 2, 1)`; worth cross-checking if debugging hangs.

Study notes:
- This file is largely a superset/evolution of 5.0; comparing `get_reg_offset`, `ring_emit_vm_flush`, and clock-gating logic against `sdma_v5_0.c` shows the main generational deltas.
- Firmware version gates are operationally important here, especially for MGCG/LS enablement and user-visible power behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.h`
Purpose: Minimal declaration header for the SDMA 5.2 IP block.

Important symbols/configuration:
- `extern const struct amdgpu_ip_block_version sdma_v5_2_ip_block;`

Dependencies:
- Same pattern as `sdma_v5_0.h`; assumes amdgpu core types are already visible.

Integration role:
- Exposes the IP block descriptor for registration elsewhere in the driver stack.

Risks:
- No internal API surface; all behavioral details remain private to the `.c` file.

Study notes:
- Header is only a linkage point, not a behavior description.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c`
Purpose: SDMA 6.x IP block driver for GC 11 generation. It updates packet encoding, queue register model, firmware format, reset flow, RAS/user-queue support, and IRQ handling for newer hardware.

Important symbols/configuration:
- `sdma_reg_list_6_0[]`: expanded debug register dump list, now queue-oriented (`QUEUE0/1/2_*`) and with more status registers.
- `sdma_v6_0_get_reg_offset()`: two-instance register mapping with a larger HYP_DEC range.
- `sdma_v6_0_load_microcode()`: uses `sdma_firmware_header_v2_0`; supports broadcast microcode loading and separate control/context switch images.
- `sdma_v6_0_mqd_init()`: fills `struct v11_sdma_mqd`, including CSA and fence debug fields.
- `sdma_v6_0_set_ras_funcs()` and `sdma_v6_0_get_csa_info()`: hooks for RAS support and SDMA CSA sizing.
- User queue support is gated in `early_init` and `sw_init` through `amdgpu_user_queue`, firmware version checks, `userq_mes_funcs`, and `sdma_v6_0_set_userq_trap_interrupts()`.

Dependencies:
- Newer headers: `gc_11_0_0_*`, `sdma_v6_0_0_pkt_open.h`, `nbio_v4_3.h`, `v11_structs.h`, `mes_userqueue.h`, `amdgpu_userq_fence.h`.
- Uses MES queue reset path (`amdgpu_mes_reset_legacy_queue`) instead of the older SDMA reset helper.
- Firmware format changes to `sdma_firmware_header_v2_0`.

Integration role:
- Registers SDMA rings and IRQs, including a separate fence IRQ path for user queues.
- Provides buffer ops, VM PTE ops, MQD init, RAS hook, CSA sizing, and optional MES-backed user queue integration.
- `hw_init` starts engines then conditionally enables trap interrupts for user queues.

Risks:
- Several features remain stubbed or minimal: `sdma_v6_0_rlc_stop()`, `sdma_v6_0_rlc_resume()`, `sdma_v6_0_set_clockgating_state()`, `sdma_v6_0_set_powergating_state()`, `sdma_v6_0_get_clockgating_state()`, `sdma_v6_0_process_illegal_inst_irq()`.
- `sdma_v6_0_process_trap_irq()` rejects `instances > 1`, so the visible code only expects two SDMA instances.
- `sdma_v6_0_set_buffer_funcs()` unconditionally overwrites `adev->mman.buffer_funcs`, unlike older guarded assignment.
- Firmware loading defaults to broadcast mode; legacy per-instance path exists but is disabled by `use_broadcast = true`.

Study notes:
- The structural shift from `GFX_RB_*` to `QUEUE0_*` registers is the biggest interface change.
- Read `sdma_v6_0_load_microcode()`, `sdma_v6_0_mqd_init()`, and `sw_init()` together to understand firmware/runtime prerequisites for user queues.
- Reset behavior changed materially: soft reset freezes queues, asserts `TH1_RESET`, toggles `GRBM_SOFT_RESET`, then restarts the whole block.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.h`
Purpose: Public declaration header for SDMA 6.0 symbols.

Important symbols/configuration:
- `extern const struct amd_ip_funcs sdma_v6_0_ip_funcs;`
- `extern const struct amdgpu_ip_block_version sdma_v6_0_ip_block;`

Dependencies:
- Exposes both the raw IP function table and the versioned IP block descriptor, unlike the 5.x headers.

Integration role:
- Lets other amdgpu code reference either the generic IP callbacks or the registered block descriptor.

Risks:
- As with the other headers, consumers must supply the relevant amdgpu type declarations before inclusion.

Study notes:
- The extra `sdma_v6_0_ip_funcs` export suggests some callers may need direct access to the function table, not just the version wrapper.
