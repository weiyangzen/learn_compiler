# Chunk Research: chunk_8d9e9e647195_0002

Source path: `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`
Line range: 3708-10239

## Scope And Role

This chunk is the implementation body and public IP-block wiring for AMDGPU GFX v10.0. It starts inside `gfx10_kiq_set_resources()` and then defines most of the GFX10 runtime operations: KIQ PM4 helpers, firmware and microcode loading, RLC clear-state and autoload flows, graphics/compute ring initialization, MQD initialization, hardware init/fini/resume/suspend, reset, clock/power gating, ring packet emission, interrupt handling, IP dump support, CU/WGP discovery, and the final `gfx_v10_0_ip_block` descriptor.

The chunk depends heavily on tables and forward declarations immediately before line 3708, including golden register tables, register dump lists, and cleaner shader data. It also exposes the main function tables consumed by the AMDGPU IP framework: `amd_ip_funcs`, `amdgpu_ring_funcs`, `amdgpu_irq_src_funcs`, `amdgpu_rlc_funcs`, MQD callbacks, and KIQ PM4 callbacks.

## APIs And Entry Points

Primary lifecycle entry points wired into `gfx_v10_0_ip_funcs` are `gfx_v10_0_early_init`, `late_init`, `sw_init`, `sw_fini`, `hw_init`, `hw_fini`, `suspend`, `resume`, `is_idle`, `wait_for_idle`, `soft_reset`, `set_clockgating_state`, `set_powergating_state`, `get_clockgating_state`, `gfx_v10_ip_dump`, and `gfx_v10_ip_print`. The exported IP block at the end names the block `AMD_IP_BLOCK_TYPE_GFX` major 10 minor 0.

Ring-facing APIs are supplied through `gfx_v10_0_ring_funcs_gfx`, `gfx_v10_0_ring_funcs_compute`, and `gfx_v10_0_ring_funcs_kiq`. They provide read/write pointer access, IB emission, fence emission, VM flush, GDS switch, HDP flush, register read/write/wait packets, NOP insertion, tests, per-queue reset, cleaner shader emission, and begin/end-use hooks for profiling/isolation.

Firmware and hardware setup APIs include `gfx_v10_0_init_microcode`, `gfx_v10_0_rlc_resume`, direct CP firmware loaders for PFP/CE/ME/MEC, RLC backdoor autoload buffer/copy/cache programming helpers, `gfx_v10_0_cp_resume`, `gfx_v10_0_cp_gfx_resume`, `gfx_v10_0_kcq_resume`, and `gfx_v10_0_kiq_resume`.

Interrupt APIs are configured by `gfx_v10_0_set_irq_funcs`: EOP, KIQ generic interrupt, privileged register fault, bad opcode, and privileged instruction fault. IRQ processors route fence completion or scheduler faults based on `amdgpu_iv_entry::ring_id`.

## Control Flow

Early initialization installs function tables, determines graphics and compute ring counts from `amdgpu_ip_version`, initializes KIQ PM4/ring/IRQ/GDS/RLC/MQD callbacks, sets RLCG register access control, and requests firmware. Software initialization then sets queue topology, enables cleaner shader support based on firmware versions and IP version, registers IRQ IDs, initializes RLC/MEC BOs, creates gfx and compute rings, initializes KIQ and MQD BOs, optionally allocates the RLC autoload buffer, calculates early GPU config, allocates dump storage, and creates sysfs nodes.

Hardware initialization programs golden registers, initializes the cleaner shader, loads SMU firmware for direct firmware loading, disables GPA mode, installs GRBM CAM remaps if needed, initializes constants and VMID/GDS state, resumes RLC, applies TCP harvesting for Navi1x, resumes CP, and applies GFX10.3 PBB/power-brake programming. CP resume conditionally loads direct firmware, brings up KIQ and KCQ, resumes normal or async gfx rings, and ring-tests every gfx and compute ring.

RLC resume has two major paths. PSP autoload waits for completion, initializes CSB, updates SPM VMID, and enables SRM outside SR-IOV. Direct/backdoor paths stop RLC, disable RLC clock/power gating registers, load RLC firmware directly or enable backdoor autoload, initialize CSB, update SPM VMID, start RLC, and then wait for autoload completion when needed. Backdoor autoload parses the PSP RLC TOC, allocates a combined firmware BO, copies TOC/GFX/SDMA ucode into TOC-defined offsets, points RLC bootload registers at the RLC payload, and then configures CP instruction-cache bases after bootload completes.

Ring command control flow is packet-oriented. IB emission writes PM4 indirect-buffer packets with VMID and preemption metadata as needed; fences use `RELEASE_MEM` or KIQ `WRITE_DATA`; pipeline sync and register waits use `WAIT_REG_MEM`; VM flush delegates to GMC TLB flush emission and syncs PFP to ME for gfx; GDS switches write GDS/GWS/OA VMID registers through packets. Per-queue preemption and reset use the KIQ ring under `kiq->ring_lock` to unmap/map queues and then poll hardware or fences.

## State And Invariants

Important persistent state is stored under `adev->gfx`: firmware pointers and versions, `cp_fw_write_wait`, cleaner shader flags and BOs, RLC BOs and function tables, MEC HPD/EOP and firmware BOs, ring arrays, MQD backups, IP dump buffers, `gfx_current_status`, CU info, config fields, and supported reset masks. `adev->gds` is initialized here with GDS/GWS/OA sizes and `gds_compute_max_wave_id`.

Queue topology varies by IP version. Navi1x-style IPs use one ME pipe and two MECs with four pipes and eight queues per pipe; GFX10.3-style IPs use one ME with two pipes and two queues per pipe, and MECs with four queues per pipe. Only one kernel graphics queue per pipe is enabled by `num_queue_per_pipe = 1`, while compute rings are allocated horizontally across MEC pipes.

Hardware register access is guarded by `srbm_mutex` when selecting ME/pipe/queue/VMID through `nv_grbm_select`, and by `grbm_idx_mutex` when selecting SE/SA/instance through `GRBM_GFX_INDEX`. RLC safe mode wraps queue reset, clock gating changes, and power gating changes where required.

MQD initialization must match ring type. Graphics MQDs program gfx HQD base, rptr/wptr poll addresses, queue priority, quantum, doorbell control, and active state. Compute/KIQ MQDs set headers, EOP base/control, PQ doorbell, MQD base/control, PQ base/control, persistent state, IB control, priorities, and active state. Backup copies are used on reset/suspend restore paths.

## Dependencies

This chunk depends on AMDGPU core APIs for BO allocation/freeing, ring allocation/commit/testing, IB allocation/scheduling, firmware requests, ucode parsing, IRQ registration, sysfs, workqueues, fences, scheduler faults, soft reset masks, GFX OFF control, GDS metadata, and GPUVM/TLB flush emission.

It uses register access macros and generated register definitions extensively: `RREG32*`, `WREG32*`, `WDOORBELL64`, `SOC15_REG_OFFSET`, `SOC15_REG_ENTRY_OFFSET`, `REG_SET_FIELD`, and `REG_GET_FIELD`, plus many `mm*`, `ix*`, and field-mask symbols for GC, SMUIO, CPC/CPG, RLC, SQ, GRBM, GDS, and CP registers.

Firmware parsing depends on `gfx_firmware_header_v1_0`, `rlc_firmware_header_v2_0`, `sdma_firmware_header_v1_0`, `RLC_TABLE_OF_CONTENT`, and `FIRMWARE_ID` layout. Direct loading assumes firmware data has already been requested into `adev->gfx.*_fw` and, for MEC, copied to `adev->gfx.mec.mec_fw_gpu_addr` by `gfx_v10_0_mec_init`.

Cross-subsystem dependencies include PSP autoload state (`adev->psp.autoload_supported`, `adev->psp.toc`), PM/SMU loading (`amdgpu_pm_load_smu_firmware`), SDMA firmware for RLC backdoor autoload, NBIO HDP flush offsets, KFD VMID boundaries, SR-IOV mode helpers, and ASIC/IP-version-specific helpers for GFX10.3 disabled SA, PBB mode, and power-brake programming.

## Risks And Edge Cases

The chunk begins inside `gfx10_kiq_set_resources`, so its function signature and initial setup are only partly visible. Any review of packet sizing must include the preceding lines and the PM4 callback table sizes to ensure emitted dword counts match allocations.

Many paths poll hardware for `adev->usec_timeout` or fixed 50 ms loops and then return `-ETIMEDOUT`, `-EINVAL`, or only log errors. Timeout behavior is central to firmware loading, RLC autoload, HQD deactivate, CP halt/unhalt, instruction-cache invalidation, ring tests, and IB preemption.

Several code paths are IP-version-specific and use alternate register names for GFX10.3 or special handling for Navi12, Cyan Skillfish, Vangogh, SR-IOV VFs, PSP autoload, direct firmware loading, and RLC backdoor autoload. Adding a new GFX10 variant requires auditing every version switch in this chunk, not only the lifecycle functions.

Doorbell and queue reset logic is sensitive. Graphics ring 0/1 doorbell ranges can override each other, KIQ protects map/unmap operations with a spinlock, and reset code must restore MQDs and clear wptr/ring state before remapping. Compute rings without doorbells intentionally hit `BUG()`, and several alignment violations also use `BUG_ON`.

Backdoor autoload uses a file-scope `rlc_autoload_info` array populated from the PSP TOC. The parser mutates CP/MES TOC offsets for 4 KB alignment and assumes TOC entries are valid, ordered enough for the total-size heuristic, and sized consistently with firmware payloads. Bad TOC metadata can produce truncated copies or undersized BO allocation.

IRQ routing assumes ring IDs map cleanly to `me_id`, `pipe_id`, and `queue_id`. EOP interrupts for MEC2 are accepted in the type switch, but `gfx_v10_0_set_compute_eop_interrupt_state` only programs ME1 because amdgpu controls only the first MEC; other pipe interrupt ownership is left to amdkfd.

The RLCG access-range hook currently calls `gfx_v10_0_check_rlcg_range` with `NULL, 0`, so it always returns false. This may be deliberate placeholder behavior for SR-IOV, but the unresolved register list source is outside this chunk.

## Unresolved Cross-Chunk References

The chunk references register dump lists, golden register arrays, cleaner shader byte arrays, clear-state data (`gfx10_cs_data`), constants, prototypes, and many packet macros declared before line 3708 or in included headers. The first lines of `gfx10_kiq_set_resources()` are also outside this chunk.

The definitions of AMDGPU core helpers such as `amdgpu_ring_init`, `amdgpu_gfx_kiq_init`, `amdgpu_gfx_mqd_sw_init`, `amdgpu_gfx_rlc_init_csb`, `amdgpu_gfx_enable_kcq`, `amdgpu_gmc_emit_flush_gpu_tlb`, and `amdgpu_gfx_profile_*` are outside this source range.

ASIC-specific data and behavior for IP versions, register field names, firmware headers, and PM4 packet encodings come from generated headers and other driver files. The actual firmware binaries and PSP TOC contents are runtime inputs and cannot be validated from this chunk alone.

The final `gfx_v10_0_ip_block` is consumed by AMDGPU's IP discovery/registration code outside this file. The call order, power-management sequencing, and interaction with KFD/SDMA/PSP/SMU are determined by that wider driver framework.
