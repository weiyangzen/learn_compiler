# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_1.c

Source group: `group-001350-e66271609b73`
Grouped report: `Docs/researches/groups/group-001350-e66271609b73_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_1.c`
- Purpose: JPEG IP block driver for `5.0.1`, wiring AMDGPU IP lifecycle, ring setup, interrupt handling, SR-IOV bring-up, queue reset, and JPEG-specific RAS/ACA support.
- Important symbols: `jpeg_v5_0_1_ip_block`, `jpeg_v5_0_1_dec_ring_vm_funcs`, `jpeg_v5_0_1_core_reg_offset()`, `jpeg_v5_0_1_start_sriov()`, `jpeg_v5_0_1_ring_reset()`, `jpeg_v5_0_1_ras_hw_ops`, `jpeg_v5_0_1_aca_info`. Register dump coverage is defined by `jpeg_reg_list_5_0_1`.
- Dependencies: heavy use of common AMDGPU helpers from `amdgpu_jpeg`, `soc15`, `mmsch_v5_0`, older JPEG emit helpers from `jpeg_v4_0_3`, VCN 5.0 register/interrupt headers, NBIO doorbells, MMHUB VM routing, RAS/ACA infrastructure.
- Integration role: exposes one `amdgpu_ip_block_version`; allocates up to `AMDGPU_MAX_JPEG_RINGS` per JPEG instance, maps interrupt source IDs to per-ring fence processing, supports per-queue reset mask export via sysfs, and binds poison interrupts plus ACA parsing into the broader AMDGPU RAS pipeline.
- Risks: `jpeg_v5_0_1_is_idle()` initializes `ret = false` and then `&=` conditions, so it can never become true; `jpeg_v5_0_1_wait_for_idle()` similarly initializes `ret = 0` then `&=` wait results, so it likely always returns `0`. Both look like logic bugs in idle detection. `jpeg_v5_0_1_start_sriov()` indexes `header.mjpegdec0[i].init_status` while iterating instances, so status interpretation is worth double-checking against MMSCH table layout.
- Study notes: this file is a good reference for how newer JPEG blocks reuse older packet emitters while changing register layout, and for how SR-IOV initialization diverges from bare-metal startup.
