## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ip.c`
Central IP-block registry/helpers for `amdgpu_device`: builds logical-to-physical instance maps, adds `amdgpu_ip_block_version` entries, and exposes generic suspend/resume, gating, idle, and validity queries. `amdgpu_ip_map_init()` currently maps only `GC_HWIP`, `SDMA0_HWIP`, and `VCN_HWIP`; `JPEG` is treated as a `VCN` alias.

It depends on `adev->ip_blocks[]`, per-block `amd_ip_funcs`, harvest masks, and `adev->ip_map`. Integration role is cross-driver dispatch: later code asks “is block X present/valid/hw-on?” through this layer. Risks/study notes: instance remapping is intentionally partial, so new HWIPs need explicit map support if logical/physical numbering diverges; `set_*gating_state()` returns the last error only; `amdgpu_device_ip_block_add()` skips harvested VCN/JPEG silently.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ip.h`
Defines the IP abstraction types used throughout the driver: `amd_hw_ip_block_type`, `amdgpu_ip_map_info`, `amdgpu_ip_block_status`, `amdgpu_ip_block_version`, and `amdgpu_ip_block`. It also provides packed IP version macros such as `IP_VERSION()` and extraction helpers.

This header is the ABI between core device management and per-IP implementations. Important configuration points are `HWIP_MAX_INSTANCE=48`, the `VCN_HWIP/UVD_HWIP/JPEG_HWIP` aliasing, and the `logical_to_dev_*` callback hooks. Study note: `AMDGPU_MAX_IP_NUM` is tied to `AMD_IP_BLOCK_TYPE_NUM`, so enum growth elsewhere affects storage sizing here.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_irq.c`
Implements IRQ lifecycle and dispatch: vector allocation, top-half handler, soft workqueues for `ih1/ih2/ih_soft`, per-source registration, enable/disable reference counting, IRQ-domain mapping, and resume-after-reset reprogramming. `amdgpu_irq_dispatch()` decodes an IV entry and routes it to either a domain IRQ, a registered source `process()` callback, or AMDKFD fallback.

Dependencies are Linux IRQ/PCI/runtime-PM APIs plus AMDGPU’s IH ring layer, RAS, and KFD hooks. Integration role is broad: every interrupt-producing IP registers `amdgpu_irq_src` objects here. Risks/study notes: `amdgpu_irq_mask/unmask()` are stubs, so the irqchip exists mainly for domain plumbing; `amdgpu_irq_put()` has RAS-specific semantics that can reject disable attempts; MSI enablement is effectively global/module-param driven.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_irq.h`
Declares the interrupt model: `amdgpu_iv_entry`, `amdgpu_irq_src`, `amdgpu_irq_src_funcs`, client/source tables, and the top-level `amdgpu_irq` state embedded in `amdgpu_device`. It also publishes node/AID mapping data used by interrupt decoding.

The important interface is `set()` plus `process()` per source, with `enabled_types` as atomic refcounts per interrupt subtype. Integration role: this header is consumed by all IP blocks that raise or handle interrupts. Study note: `AMDGPU_IRQ_CLIENTID_MAX` comes from `SOC15_IH_CLIENTID_MAX`, so client table sizing is architecture-coupled rather than purely generic.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_isp.c`
Provides the ISP IP-block glue: early version selection (`4.1.0` vs `4.1.1`), firmware loading through PSP, basic hw init/fini/suspend/resume forwarding, and exported buffer-allocation helpers for an external V4L2/MFD ISP device. The exported helpers create GTT-backed BOs usable by ISP firmware or imported dmabufs.

It depends on `amdgpu_isp` function tables, PSP firmware infrastructure, `mfd_cell` platform data, and BO allocation helpers. Integration role is to bridge DRM-owned GPU memory management with a separate ISP child device. Risks/study notes: unsupported IP versions fail hard in `isp_early_init()`, clock/power gating hooks are placeholders returning success, and `isp_kernel_buffer_alloc()` checks `!cpu_addr` instead of `!*cpu_addr`, so post-allocation validation is weak.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_isp.h`
Declares the ISP-specific state carried in `adev->isp`: function table, MFD resources, platform data, firmware pointer, and PM domain. It also exposes the two supported `amdgpu_ip_block_version` descriptors.

This header is the contract between generic IP management and ISP-version backends (`isp_v4_1_0`, `isp_v4_1_1`). Important configuration is `ISP_REGS_OFFSET_END` and the very small `isp_funcs` surface: only lifecycle hooks are modeled here. Study note: most operational detail is deferred to versioned backend files not shown in this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_job.c`
Implements GPU scheduler job allocation, submission, execution, timeout handling, and teardown. Key flows are `amdgpu_job_alloc*()`, `amdgpu_job_submit()`, backend ops (`prepare_job`, `run_job`, `timedout_job`, `free_job`), and coredump/reset behavior in `amdgpu_job_timedout()`.

Dependencies include DRM scheduler, fences, VMID management, IB allocation/scheduling, reset/recovery, XGMI hive coordination, and coredump infrastructure. Integration role is the submission core for rings across IPs. Risks/study notes: timeout recovery has many branches and side effects, `amdgpu_job_stop_all_jobs_on_sched()` is explicitly documented as racy/temporary, and resource freeing depends on fence initialization state, so lifetime bugs here would be subtle.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_job.h`
Defines `struct amdgpu_job`, scheduler/job helper macros, internal kernel job IDs, and public allocation/submission APIs. The structure packages VM state, explicit sync, HW fences, gang-submit linkage, per-job resources, user fences, shadow/CSA/GDS addresses, and a flexible array of IBs.

This header is the main submission-side ABI between CS parsing, VM code, ring code, and the DRM scheduler backend. Important symbols are `AMDGPU_PREAMBLE_*`, `AMDGPU_KERNEL_JOB_ID_*`, and `AMDGPU_FENCE_MES_QUEUE_ID_MASK` consumers elsewhere. Study note: `amdgpu_job_ring()` assumes `base.entity` is valid, so direct-submit users must avoid it.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_jpeg.c`
Implements common JPEG block support: software init/fini, idle-time power gating, ring self-tests, poison/RAS handling, debugfs/sysfs exposure, IP-state dump/print, PSP SRAM update, and JPEG command-stream validation. The idle worker gates the JPEG IP once no fences and no submissions remain.

Dependencies are BO management, ring/job submission, power-gating APIs, RAS, PSP, debugfs/sysfs, and SOC register macros. Integration role: shared JPEG support used by versioned JPEG backends and KMS info paths. Risks/study notes: gating logic relies on `total_submission_cnt` plus emitted fences and can be timing-sensitive; `amdgpu_jpeg_dec_set_reg()` ignores its `handle` argument; CS parsing only recognizes limited packet forms and hard-fails on anything outside allowed register ranges.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_jpeg.h`
Declares JPEG constants, register-access macros for DPG/SRAM programming, per-instance/ring state, RAS wrapper structs, and the top-level `amdgpu_jpeg` state. It also exports helpers for lifecycle, tests, RAS, power-management helpers, dumps, and CS parsing.

Important configuration includes maximum instances/rings, allowed register ranges, harvest bits, and the `caps`/`supported_reset` fields that feed userspace and debug interfaces. Study note: many macros directly assume an `adev` variable in scope, so they are convenience macros for backend C files rather than general-purpose helpers.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_kms.c`
Contains major DRM/KMS driver entry points: device load/unload, open/postclose/release, vblank enable/disable and counter logic, large portions of `AMDGPU_INFO_*` ioctl handling, firmware info reporting, and debugfs firmware dumps. `amdgpu_hw_ip_info()` and `AMDGPU_INFO_HW_IP_COUNT` bridge userspace queries to internal IP/ring topology.

Dependencies are extensive: core device init, runtime PM, ACPI, VM/pasid management, user queue manager, display/vblank, firmware metadata, XCP partitioning, and many IP submodules. Integration role is userspace-facing orchestration. Risks/study notes: the info ioctl is a dense compatibility surface with many type-specific branches; JPEG-vs-VCN IP selection depends on whether a distinct JPEG block was registered; instance counts can be partition-aware via XCP, so callers must not assume global counts.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_lsdma.c`
Provides generic large-size DMA helper loops around hardware-specific LSDMA ops. `amdgpu_lsdma_copy_mem()` and `amdgpu_lsdma_fill_mem()` split operations into chunks no larger than `0x2000000`, while `amdgpu_lsdma_wait_for()` polls a register until masked equality or timeout.

It depends on `adev->lsdma.funcs` being populated by ASIC-specific code. Integration role is a thin common wrapper that normalizes size limits and timeout behavior. Risk/study note: there is no null-check for `adev->lsdma.funcs`, so callers rely on correct earlier setup.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_lsdma.h`
Defines the LSDMA function table and exported helpers. The interface is minimal: copy, fill, and an optional memory power-gating update hook.

This header is an ASIC-backend contract, not a full subsystem. Study note: only the common helpers are implemented here; queueing, synchronization, and engine programming details live in backend-specific code outside this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mca.c`
Implements MCA/RAS support for machine-check style error banks: raw CE/UE counting from MCA status registers, RAS block registration for `mp0/mp1/mpio`, cache/list management for MCA bank entries, SMU callback integration, logging, and debugfs dumping. The `mca_bank_set` helpers build transient/cached linked lists of decoded entries.

Dependencies are RAS core, UMC helpers, SMU-provided `amdgpu_mca_smu_funcs`, mutex/list utilities, and debugfs. Integration role is converting firmware/SMU MCA reports into AMDGPU RAS accounting. Risks/study notes: UE bank updates are intentionally one-shot during recovery via `ue_update_flag`; cache merging duplicates entries instead of moving nodes, so large repeated error sets could grow memory use until dispatched.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mca.h`
Defines MCA register-field macros, error/IP enums, RAS wrapper structs, bank entry/cache structures, and the SMU callback interface used by `amdgpu_mca.c`. It also declares the public MCA/RAS entry points.

Important symbols are the status-bit extraction macros, `amdgpu_mca_error_type`, and `struct amdgpu_mca_smu_funcs`, which is the backend extension point. Study note: `mca_caches` is sized by `AMDGPU_MCA_ERROR_TYPE_DE`, so only UE and CE caches exist; deferred errors are classified during CE handling, not stored as a third cache.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.c`
Implements common MES support: doorbell allocation, event-log BO setup, scheduler/query WB slots, queue/HQD masks, suspend/resume-all, legacy queue map/unmap/reset, hung-queue detection, register misc ops, HDP flush, shader debugger controls, firmware loading, and enforce-isolation updates. It is the core control plane for MES-managed scheduling.

Dependencies include WB management, BO allocation, firmware loading, doorbells, ring metadata, GFX/SDMA topology, and backend `amdgpu_mes_funcs`. Integration role is to centralize all generic MES resource management before ASIC-specific command emitters take over. Risks/study notes: lock discipline is critical because `amdgpu_mes_lock()` disables reclaim; hung-queue detection depends on firmware populating a shared GTT array; firmware naming has multiple fallback paths across generations and unified MES mode.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.h`
Declares MES state, queue/gang/process-facing input structs, misc-op payloads, the backend function table, and the special MES lock helpers. It captures firmware BOs, per-pipe rings, VMID/HQD masks, doorbells, event-log buffers, query fences, hung-queue arrays, and cooperative-dispatch resources.

This is the interface between common MES logic, ASIC-specific MES implementations, and higher-level queue management. Important configuration includes pipe counts, version masks, aggregated doorbells, and the reclaim-safe `amdgpu_mes_lock/unlock` contract. Study note: the lock comment is operationally important; code taking MES lock must avoid acquiring unrelated reclaim-prone locks underneath.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mes_ctx.h`
Defines the in-memory layout of MES context metadata used for GFX, compute, and SDMA rings, including ring buffers, CSA/shadow-like areas, WB slots, and IB test space. It also defines `amdgpu_mes_ctx_data` metadata BO tracking and gang-ID storage per HW IP.

Integration role is structural: other code can allocate/program a context BO knowing precise offsets and sizes. Risks/study notes: this header encodes fixed layout assumptions (`PAGE_SIZE * 4` rings, 256-DW IB test area, exact max ring counts), so backend firmware and host-side emit paths must stay consistent; `AMDGPU_FENCE_MES_QUEUE_FLAG` macros are duplicated verbatim.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mmhub.c`
Very small file that registers the MMHUB RAS block. `amdgpu_mmhub_ras_sw_init()` names the block `"mmhub"`, assigns `AMDGPU_RAS_BLOCK__MMHUB`, and leaves late-init behavior to the generic default path.

It depends only on RAS registration infrastructure and `adev->mmhub.ras`. Integration role is bookkeeping so MMHUB errors can be surfaced through the shared RAS framework. Study note: no interrupt hookup or error parsing is present here; that must come from other MMHUB-specific code.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mmhub.h`
Declares MMHUB RAS IDs, function table, client-ID naming helpers, and the top-level `amdgpu_mmhub` state. The function table covers frame-buffer location, GART control, VM PT setup, clock/power gating, fault enablement, and XGMI info.

This header is the ASIC-backend contract for MMHUB operations. Important helpers are `amdgpu_mmhub_init_client_info()` and `amdgpu_mmhub_client_name()`, which let fault/reporting code translate MMHUB client IDs into read/write names. Study note: `client_ids` is optional metadata; `amdgpu_mmhub_client_name()` returns `NULL` when out of range.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mode.h`
Large display/KMS type header defining CRTCs, connectors, encoders, audio pins, I2C buses, display callback tables, properties, and mode-management helpers. It also defines DRM-visible enums such as HPD IDs, vblank/pageflip IRQ slots, underscan/scaling options, and many per-plane/CRTC color-management properties.

Dependencies are DRM display headers, I2C, DP/MST, AMD display manager glue, and `amdgpu_irq.h`. Integration role is structural: this is the shared display-side object model used by KMS entry points and display backend code. Study notes: `AMDGPU_MAX_CRTCS/PLANES/HPD_PINS` are hard limits baked into many arrays; display color-property fields show how much of the user ABI is anchored in this private driver state.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_nbio.c`
Contains NBIO/PCIe-facing RAS registration plus PCIe replay-count helpers. `amdgpu_nbio_ras_sw_init()` registers `"pcie_bif"` as an RAS block, and `amdgpu_nbio_ras_late_init()` enables two NBIO-related IRQ sources when the block is supported.

Dependencies are RAS, IRQ refcounting, and backend `nbio.funcs`. Integration role is small but important for PCIe/BIF error reporting and telemetry. Risks/study notes: replay-count support requires both generic ASIC support and NBIO backend support, and late-init error handling tears the RAS block back down if either IRQ enable fails.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_nbio.h`
Declares NBIO register descriptions, RAS wrapper hooks, the large `amdgpu_nbio_funcs` table, and the top-level `amdgpu_nbio` state. The function table spans doorbells, PCI config windows, HDP flush offsets, ASPM, clock gating, partition queries, replay count, and register remapping.

This header is a major ASIC abstraction point for northbridge/IO access. Important symbols include `nbio_hdp_flush_reg` and the two RAS IRQ sources stored in `struct amdgpu_nbio`. Study note: many higher-level helpers only check for function-pointer presence, so backend completeness directly controls feature availability rather than compile-time configuration.
