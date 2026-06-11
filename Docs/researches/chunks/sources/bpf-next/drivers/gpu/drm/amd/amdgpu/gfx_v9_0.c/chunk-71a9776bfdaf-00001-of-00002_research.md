## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c` (chunk 1/2)

**Purpose**  
This chunk is the main AMDGPU GFX9 backend for GC/CP/RLC bring-up and runtime control across multiple ASICs (Vega10/12/20, Raven/Picasso/Renoir, Arcturus, Aldebaran, etc.). It covers firmware declaration/loading, golden register programming, ring and queue setup, RLC power-management state, MQD/KIQ/KCQ control, ECC/RAS handling, and low-level PM4 packet emission helpers.

**Important symbols and configuration**  
- `MODULE_FIRMWARE(...)`: declares required microcode blobs per ASIC and per engine (`ce`, `pfp`, `me`, `mec`, `mec2`, `rlc`), including special cases like `picasso_rlc_am4.bin`, `raven_kicker_rlc.bin`, `aldebaran_sjt_mec*.bin`.
- `gc_reg_list_9`, `gc_cp_reg_list_9`: register inventories used for IP state dump/print; they define what debug snapshots include for core GFX and compute queues.
- `golden_settings_gc_*[]`: per-IP-version register programming tables. `gfx_v9_0_init_golden_registers()` is a major policy switchpoint keyed by `amdgpu_ip_version()`.
- `ras_gfx_subblocks[]`, `ta_ras_gfx_subblock`, `gfx_v9_0_ras_fields[]`, `gfx_v9_0_edc_counter_regs[]`: map driver-visible GFX RAS subblocks to TA indices, supported error types, and counter registers/fields.
- `gfx_v9_0_kiq_pm4_funcs`: KIQ-side queue management PM4 emitters (`map_queues`, `unmap_queues`, `query_status`, `invalidate_tlbs`, `reset_hw_queue`).
- `gfx_v9_0_gfx_funcs`, `gfx_v9_0_rlc_funcs`, `gfx_v9_0_ip_funcs`, ring-func tables: bind this implementation into core AMDGPU abstractions.
- `amdgpu_gfxoff_quirk_list`, `gfx_v9_0_check_if_need_gfxoff()`: policy gate for GFXOFF/power-gating enablement based on ASIC, firmware version, and system quirks.
- `gfx_v9_0_check_fw_write_wait()`: enables fast register-write wait paths only for firmware versions known to support them; otherwise code falls back to helper-based waits.

**Dependencies visible in the chunk**  
- Core AMDGPU subsystems: rings, IB scheduling, fences, IRQ registration, MQD allocation, BO creation, writeback slots, sysfs, RAS, gfxoff/power gating.
- SoC15 register access/macros: `WREG32_SOC15*`, `RREG32_SOC15*`, `SOC15_REG_OFFSET`, `REG_SET_FIELD`, `REG_GET_FIELD`.
- ASIC-specific helpers from sibling files: `gfx_v9_4_*`, `gfx_v9_4_2_*`, cleaner shader blobs, clear-state tables (`gfx9_cs_data`), firmware header parsers.
- PSP/RAS path: `psp_ras_trigger_error()` for error injection and TA mapping.
- Atom firmware / SMU / PM: used for gfx-info probing and firmware-selection quirks.

**Integration role**  
- `gfx_v9_0_early_init()` wires function tables, selects number of GFX rings, initializes register-access metadata, and loads firmware.
- `gfx_v9_0_sw_init()` allocates software state: IRQs, MEC BOs, gfx/compute rings, optional SW gfx rings with ring muxing, KIQ, MQDs, RAS/sysfs, debug dump buffers.
- `gfx_v9_0_hw_init()` applies golden settings, initializes constants and TCP hashing config, resumes RLC, then resumes CP/GFX/KCQ/KIQ.
- `gfx_v9_0_hw_fini()/suspend()/resume()` handle teardown and restore sequencing, including SR-IOV-specific behavior and reset-safe shortcuts.
- Ring emit helpers (`emit_ib`, `emit_fence`, `emit_vm_flush`, `emit_pipeline_sync`, metadata packets, preemption helpers) are the hardware-facing ABI between scheduler/job code and GFX9 PM4 command streams.

**Notable logic paths**  
- **Firmware loading**: `gfx_v9_0_init_microcode()` splits CP-GFX, RLC, and CP-compute firmware loading; ASIC-specific filename selection is embedded here rather than abstracted elsewhere.
- **Queue lifecycle**: KIQ manages queue map/unmap/reset via PM4; compute queues are described by `struct v9_mqd`, initialized by `gfx_v9_0_mqd_init()`, restored from backup when possible, and reactivated through KIQ.
- **RLC/save-restore**: `gfx_v9_1_init_rlc_save_restore_list()` rewrites indirect register lists into scratch RAM/index tables; this is required for some gfxoff-capable RLC v2.1 paths.
- **Power/clock gating**: multiple layers are controlled separately: CP power gating, GFX coarse-grain PG, per-CU MGPG, MGCG/MGLS, 3D CGCG/CGLS, and GFXOFF handshake.
- **ECC/RAS**: chunk includes both workaround execution (`gfx_v9_0_do_edc_*_workarounds`) and runtime counting/injection paths; UTC/ATC memory ECC counters are handled outside the generic `gfx_v9_0_ras_fields[]` flow.

**Risks and sharp edges**  
- Very high branch complexity on `IP_VERSION(...)`; behavior is firmware- and ASIC-sensitive, so regressions are easy when adding a new ASIC or touching shared helpers.
- Many sequences depend on strict ordering, safe-mode entry, GRBM selection, and timeout polling; failures can leave queues or RLC partially programmed.
- Firmware-version gates (`*_fw_write_wait`, gfxoff enablement, cleaner shader enablement, doorbell range enlargement) materially change control flow and are easy to break with stale assumptions.
- Debug/IP-dump arrays and EDC register arrays are effectively hand-maintained ABI lists; mismatch with hardware docs or later code changes will silently degrade diagnostics.
- Some logic is intentionally asymmetric: e.g. amdgpu only programs first MEC interrupt paths in places, while KFD owns others.
- The chunk ends inside `gfx_v9_0_sw_ring_funcs_gfx`, so the full ring-func tables and later code are not visible here.

**Study notes**  
- Read this file as layered subsystems, not top-to-bottom: `firmware -> early/sw init -> hw init/resume -> ring emit helpers -> RAS/ECC -> IRQ handlers`.
- The most central state object is `adev->gfx`; nearly every helper mutates a sub-structure there.
- When tracing queue behavior, follow `gfx_v9_0_compute_ring_init()` -> `gfx_v9_0_mqd_init()` -> `gfx_v9_0_kcq_init_queue()` -> KIQ map/unmap PM4 helpers.
- For suspend/resume or reset analysis, focus on `gfx_v9_0_rlc_resume()`, `gfx_v9_0_cp_resume()`, `gfx_v9_0_hw_fini()`, `gfx_v9_0_reset_kgq()`, and `gfx_v9_0_reset_kcq()`.
- For RAS, separate “counter plumbing” from “workaround dispatch shaders”; they are related operationally but implemented through different mechanisms.
