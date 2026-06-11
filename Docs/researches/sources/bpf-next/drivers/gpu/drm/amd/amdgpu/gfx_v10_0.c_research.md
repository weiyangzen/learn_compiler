# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c/chunk-6df4ab16377c-00001-of-00002_research.md` |
| 2 | 262144-462056 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c/chunk-6df4ab16377c-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6df4ab16377c-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`

- Purpose: this chunk is the hardware-description and bring-up half of the AMDGPU GFX10/GFX10.3 driver. It is dominated by ASIC-specific constants, firmware declarations, register dump lists, and large “golden settings” tables rather than executable logic.
- Important symbols/configuration: `GFX10_NUM_GFX_RINGS_*`, `GFX10_MEC_HPD_SIZE`, `F32_CE_PROGRAM_RAM_SIZE`, `RLCG_UCODE_LOADING_START_ADDRESS`, many ad hoc `mm...`/`..._MASK` defines for registers not covered by generic headers, `DEFAULT_SH_MEM_CONFIG` (64-bit addressing, unaligned mode, retry-all, instruction prefetch), and `CYAN_SKILLFISH_GB_ADDR_CONFIG_GOLDEN` as a visible workaround/default.
- Firmware surface: the `MODULE_FIRMWARE(...)` entries enumerate required microcode blobs for multiple GC10 families and steppings (`navi10`, `navi12`, `navi14`, `sienna_cichlid`, `navy_flounder`, `vangogh`, `dimgrey_cavefish`, `beige_goby`, `yellow_carp`, `cyan_skillfish2`, `gc_10_3_6`, `gc_10_3_7`). These names are part of the kernel-to-userspace firmware loading contract.
- Dependencies: Linux kernel headers (`delay`, `firmware`, `module`, `pci`), AMDGPU core headers (`amdgpu.h`, `amdgpu_gfx.h`, `amdgpu_psp.h`), ASIC-family headers (`nv.h`, `nvd.h`), generated register offset/mask headers, IRQ source enums, and SoC15/platform helpers (`soc15*.h`, `clearstate_gfx10.h`, `v10_structs.h`, `gfx_v10_0_cleaner_shader.h`, `nbio_v2_3.h`).
- Integration role: `gc_reg_list_10_1`, `gc_cp_reg_list_10`, and `gc_gfx_queue_reg_list_10` define register snapshots used by debug/recovery paths. The many `golden_settings_gc_*` arrays appear to feed ASIC/stepping-specific init sequences. The `golden_settings_gc_rlc_spm_*` tables are specifically for RLC SPM timing/programming and repeatedly switch `mmGRBM_GFX_INDEX`, showing per-SE/per-instance programming.
- Visible forward declarations show the later file likely owns most GC IP hooks: ring functions, IRQ functions, GDS init, RLC/MQD setup, CU discovery, GPU clock counter reads, SE/SH selection, TLB invalidation, RLC autoload buffer management, power-brake sequencing, and powergating.
- Risks: the golden/SPM tables are extremely large and hand-maintained, so copy/paste or mask/value mistakes can create hard-to-debug hangs. Repeated register entries in dump lists and header-dump arrays are probably intentional sequential reads, but they are also an obvious maintenance hazard. Several per-ASIC tables are empty with `Pending on emulation bring up`, so coverage is visibly incomplete in this chunk.
- Study notes: treat `SOC15_REG_ENTRY_STR` and `SOC15_REG_GOLDEN_VALUE` as the main abstractions here. Separate the file mentally into four concerns: firmware naming, register dump coverage, generic GC defaults, and ASIC-specific workaround tables. Since this is only chunk 1, the actual call sites that apply these tables or bind these prototypes should be confirmed in the next chunk rather than inferred.

### Chunk 2: `chunk-6df4ab16377c-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`

Partial chunk covering most of the GFX10 bring-up, queue management, firmware loading, ring emission, reset, and interrupt plumbing for AMDGPU GC 10.x devices.

**Purpose**
- Implements the `amdgpu` GFX IP block backend for GFX10-class GPUs by wiring hardware-specific register programming into generic AMDGPU lifecycles.
- This chunk is the operational core: KIQ/KCQ/KGQ queue setup, CP/RLC firmware load paths, ring function tables, IRQ handlers, clock/power gating, queue reset/preemption, CU/RB discovery, and diagnostic dump support.

**Important symbols and configuration**
- Function tables that integrate this file into the driver:
  - `gfx_v10_0_ip_funcs`: top-level IP block lifecycle (`early_init`, `sw_init`, `hw_init`, suspend/resume, reset, dump, gating).
  - `gfx_v10_0_ring_funcs_gfx`, `gfx_v10_0_ring_funcs_compute`, `gfx_v10_0_ring_funcs_kiq`: per-ring packet emission and pointer/reset behavior.
  - `gfx_v10_0_rlc_funcs`, `gfx_v10_0_rlc_funcs_sriov`: RLC lifecycle, clear-state-buffer support, safe mode, SPM VMID updates.
  - `gfx_v10_0_eop_irq_funcs`, `gfx_v10_0_kiq_irq_funcs`, fault IRQ func tables.
  - `gfx_v10_0_kiq_pm4_funcs`: PM4 queue management helpers for KIQ map/unmap/query/reset.
- Key lifecycle entry points:
  - `gfx_v10_0_early_init()`: selects ring counts, function tables, RLCG access control, and loads microcode metadata.
  - `gfx_v10_0_sw_init()`: sizes queue topology by `IP_VERSION`, registers IRQ sources, allocates MEC/RLC/KIQ/MQD state, initializes rings/sysfs.
  - `gfx_v10_0_hw_init()`: programs golden registers, SMU/RLC/CP, constants, remapping, queue resume, and power-brake setup.
  - `gfx_v10_0_hw_fini()/suspend()/resume()`: orderly shutdown/restart.
- Firmware / binary-loading paths:
  - `gfx_v10_0_init_microcode()` requests `pfp`, `me`, `ce`, `rlc`, `mec`, optional `mec2` firmware and interprets firmware headers.
  - Direct load path: `gfx_v10_0_cp_gfx_load_*_microcode()`, `gfx_v10_0_cp_compute_load_microcode()`, `gfx_v10_0_rlc_load_microcode()`.
  - RLC backdoor autoload path: TOC parsing and BO packing via `gfx_v10_0_parse_rlc_toc()`, `gfx_v10_0_rlc_backdoor_autoload_*()`.
- Queue/MQD setup:
  - Graphics MQD: `gfx_v10_0_gfx_mqd_init()`.
  - Compute/KIQ MQD: `gfx_v10_0_compute_mqd_init()`.
  - Ring init: `gfx_v10_0_gfx_ring_init()`, `gfx_v10_0_compute_ring_init()`, `gfx_v10_0_kiq_init_queue()`, `gfx_v10_0_kcq_init_queue()`, `gfx_v10_0_kgq_init_queue()`.
- Packet emission helpers worth studying:
  - `gfx_v10_0_ring_emit_ib_gfx()`, `gfx_v10_0_ring_emit_ib_compute()`
  - `gfx_v10_0_ring_emit_fence()`, `gfx_v10_0_ring_emit_vm_flush()`, `gfx_v10_0_ring_emit_hdp_flush()`
  - `gfx_v10_0_ring_emit_cntxcntl()`, `gfx_v10_0_ring_emit_ce_meta()`, `gfx_v10_0_ring_emit_de_meta()`
  - `gfx_v10_0_emit_mem_sync()`, `gfx_v10_0_ring_emit_cleaner_shader()`
- Hardware configuration and discovery:
  - `gfx_v10_0_gpu_early_init()`, `gfx_v10_0_constants_init()`, `gfx_v10_0_setup_rb()`, `gfx_v10_0_get_cu_info()`, `gfx_v10_0_get_tcc_info()`.
  - `gfx_v10_0_init_compute_vmid()` / `gfx_v10_0_init_gds_vmid()` program per-VMID apertures and GDS/GWS/OA access.
  - `gfx_v10_0_check_grbm_cam_remapping()` / `gfx_v10_0_setup_grbm_cam_remapping()` establish UMD-to-real-register remaps.

**Dependencies visible in the chunk**
- Heavy dependence on AMDGPU core abstractions:
  - `struct amdgpu_device`, `struct amdgpu_ring`, `struct amdgpu_ip_block`, `struct amdgpu_ib`, `struct amdgpu_irq_src`.
  - BO helpers: `amdgpu_bo_create_reserved`, `amdgpu_bo_free_kernel`, `amdgpu_bo_gpu_offset`.
  - IB/ring helpers: `amdgpu_ring_alloc/commit/write`, `amdgpu_ib_get/schedule/free`, `amdgpu_ring_test_helper`.
  - Firmware helpers: `amdgpu_ucode_request`, `amdgpu_gfx_cp_init_microcode`, `amdgpu_gfx_rlc_init_microcode`.
- Register access/macros:
  - `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `PACKET3(...)`, many field macros.
- DRM/kernel subsystems:
  - Fences and scheduling: `dma_fence_wait_timeout`, `amdgpu_fence_process`, `drm_sched_fault`.
  - Concurrency: `mutex_lock`, `spin_lock_irqsave`, `atomic64_set/read`, delayed work.
- Cross-IP dependencies:
  - PSP/SMU firmware autoload state, SDMA firmware blobs, NBIO flush offsets, GFXOFF / power gating hooks.

**Integration role**
- This file is where generic AMDGPU scheduling, VM flushing, fence signaling, queue reset, and firmware management become GFX10-specific register sequences.
- It bridges three command-processing domains:
  - GFX rings (`gfx_ring[]`)
  - Compute rings (`compute_ring[]`)
  - KIQ administrative ring (`kiq[0].ring`) used to map/unmap/reset other queues.
- The static `gfx_v10_0_ip_block` exports the implementation into the driver’s IP block registry.

**Risks and sensitive areas**
- `IP_VERSION` branching is pervasive. Behavior differences for `10.1.x`, `10.3.x`, SR-IOV, and specific steppings are scattered; regressions are easy when adding a new ASIC variant.
- Timeout-driven polling is everywhere (`usec_timeout`, fixed 50ms cache invalidation waits). Failure paths often only log and continue or return late.
- Firmware loading is split across direct load, PSP autoload, and RLC backdoor autoload. The control flow in `gfx_v10_0_rlc_resume()` and `gfx_v10_0_cp_resume()` is critical.
- Global `rlc_autoload_info[]` is mutable shared state populated by TOC parsing; correctness depends on parse order and TOC contents.
- Reset/preemption logic is fragile:
  - `gfx_v10_0_ring_preempt_ib()`
  - `gfx_v10_0_reset_kgq()`
  - `gfx_v10_0_reset_kcq()`
  These depend on KIQ availability, queue doorbells, trail fences, and HQD deactivate polling.
- The SR-IOV RLCG access hook is effectively stubbed in this chunk:
  - `gfx_v10_0_is_rlcg_access_range()` calls `gfx_v10_0_check_rlcg_range(..., NULL, 0)` and always returns false with visible code.
- There are multiple `BUG()` / `BUG_ON()` / `WARN_ON()` paths in packet emission and ASIC selection, so invalid state can escalate to hard failure.
- Several routines intentionally bypass validation because of known firmware/header quirks, e.g. RLC header size comment in `gfx_v10_0_init_microcode()`.

**Study notes**
- Best reading order for this chunk:
  1. `gfx_v10_0_early_init()` and function table setters.
  2. `gfx_v10_0_init_microcode()` and the direct/autoload firmware helpers.
  3. `gfx_v10_0_sw_init()` then `gfx_v10_0_hw_init()`.
  4. Ring/MQD init for GFX, compute, and KIQ.
  5. Ring emit functions and reset/preemption paths.
  6. IRQ handlers and dump/gating support.
- Distinguish carefully between:
  - KGQ: graphics kernel queue
  - KCQ: compute kernel queue
  - KIQ: kernel interface queue used to manage other queues
- Clear-state handling matters for graphics bring-up:
  - `gfx_v10_0_get_csb_size()`, `gfx_v10_0_get_csb_buffer()`, `gfx_v10_0_init_csb()`, `gfx_v10_0_cp_gfx_start()`.
- The cleaner shader is optional and firmware-version gated in `gfx_v10_0_sw_init()`, then emitted as a dedicated PM4 packet via `gfx_v10_0_ring_emit_cleaner_shader()`.
- For debugging hangs or firmware issues, the most relevant entry points in this chunk are:
  - `gfx_v10_0_ring_test_ring()`, `gfx_v10_0_ring_test_ib()`
  - `gfx_v10_0_soft_reset()`
  - `gfx_v10_ip_dump()` / `gfx_v10_ip_print()`
  - interrupt handlers for EOP and privileged/bad-op faults.
