## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_hdcp.c`
- Purpose: full HDMI HDCP 1.x authentication state machine for MSM HDMI, including sink DDC exchanges, HDCP engine register programming, repeater handling, IRQ-driven completion, and automatic re-auth.
- Important symbols: `struct hdmi_hdcp_ctrl` carries all session state; `enum hdmi_hdcp_state` models lifecycle; `msm_hdmi_hdcp_auth_work()` runs Part I/II auth; `msm_hdmi_hdcp_reauth_work()` tears down and retries; `msm_hdmi_hdcp_scm_wr()` optionally routes HDCP register writes through `qcom_scm_hdcp_req()` when TrustZone owns HDCP.
- Dependencies: `hdmi_read()/hdmi_write()`, `hdmi_qfprom_read()`, `i2c_transfer()` via `msm_hdmi_ddc_read/write()`, workqueues, waitqueues, and QCOM SCM firmware hooks. It also relies on register definitions and HPD/DDC/HDCP blocks declared in `hdmi.h`.
- Integration role: this is the content-protection layer used after HDMI link detection/power-up. `msm_hdmi_hdcp_on/off/init/destroy/irq` are the driver-facing entry points.
- Risks: substantial hardware sequencing complexity; many polling loops with fixed retry budgets; abort/cancel is event-driven and interleaves with workqueue teardown. `msm_hdmi_hdcp_hw_ddc_clean()` is worth re-reading because its `hw_not_ready` break condition looks counterintuitive for a “wait until clean” loop. The `off()` comment says state should be made inactive before reauth observes it, but the actual state assignment happens later.
- Study notes: follow the code in protocol order: AKSV/QFPROM validation, Part I `An/AKSV/BKSV/R0'`, then repeater Part II `BCAPS/BSTATUS/KSV FIFO/V'`. The code also shows the split between software DDC use early in auth and hardware arbitration restored before encryption.

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_hpd.c`
- Purpose: HDMI hotplug detect control, IRQ handling, PHY reset, and connector presence detection.
- Important symbols: `msm_hdmi_hpd_enable()` powers runtime PM, resets PHY, enables HPD interrupt/debounce, and toggles HPD sense; `msm_hdmi_hpd_disable()` disables IRQs and restores mode; `msm_hdmi_hpd_irq()` ACKs/re-arms edge handling and queues `hpd_work`; `msm_hdmi_bridge_detect()` reconciles GPIO vs register state.
- Dependencies: DRM bridge API, runtime PM, GPIO descriptors, `state_mutex`, `reg_lock`, and low-level HDMI register access.
- Integration role: front-end cable detection path for the HDMI bridge. It decides when userspace sees connector connect/disconnect events.
- Risks: detection intentionally trusts GPIO more than hardware status if they disagree, which hides underlying inconsistency rather than resolving it. `detect_reg()` runtime-PM roundtrip happens on each check. Retry loop in `msm_hdmi_bridge_detect()` busy-waits with `mdelay(10)`.
- Study notes: separate “event path” (`*_irq`) from “state sampling path” (`detect_reg/detect_gpio`). PHY reset polarity depends on two hardware-defined “reset low” bits.

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_i2c.c`
- Purpose: exposes the HDMI DDC engine as a Linux `i2c_adapter`, using hardware transaction registers rather than bit-banging.
- Important symbols: `struct hdmi_i2c_adapter`, `init_ddc()`, `ddc_clear_irq()`, `sw_done()`, and `msm_hdmi_i2c_xfer()` which translates up to four `i2c_msg`s into HDMI DDC FIFO/transaction programming.
- Dependencies: HDMI DDC registers, runtime PM, waitqueues, and Linux I2C core.
- Integration role: shared DDC transport for EDID and other HDMI sideband reads, and also indirectly used by HDCP helper logic through `hdmi->i2c`.
- Risks: `num` is silently clamped to `MAX_TRANSACTIONS` (`4`); callers asking for more may see partial completion semantics. Return value is `i` on success, so NACK handling inside the readback loop can surface as a short transfer rather than a hard error. Timeout diagnostics depend on SW-done IRQ state, not only transaction status.
- Study notes: address phase is encoded as data bytes in the DDC FIFO. For reads, the controller records result bytes internally and the driver replays them through `REG_HDMI_DDC_DATA` using saved indices.

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy.c`
- Purpose: generic HDMI PHY platform driver: maps PHY MMIO, acquires regulators/clocks, enables runtime PM, and dispatches to SoC-specific PHY/PLL init.
- Important symbols: `msm_hdmi_phy_resource_init()`, `msm_hdmi_phy_resource_enable/disable()`, `msm_hdmi_phy_powerup/powerdown()`, `msm_hdmi_phy_pll_init()`, and `msm_hdmi_phy_probe()`.
- Dependencies: DT match data (`struct hdmi_phy_cfg`), regulators, clocks, runtime PM, `msm_ioremap()`, and SoC-specific `msm_hdmi_pll_*_init()` helpers.
- Integration role: common resource layer under the SoC-specific PHY configuration files. The DT table selects the right `hdmi_phy_cfg`.
- Risks: `msm_hdmi_phy_resource_enable()` logs clock-enable failures but does not unwind previously enabled clocks/regulators or runtime PM before returning error. Probe similarly returns on some failure paths after enabling resources. This file is resource-lifecycle critical.
- Study notes: the generic driver does not know register programming details; those live in `hdmi_phy_*` and `hdmi_pll_*` files. `powerup/powerdown` hooks are optional.

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy_8960.c`
- Purpose: fixed register programming for the 8960 HDMI PHY.
- Important symbols: `hdmi_phy_8960_powerup()`, `hdmi_phy_8960_powerdown()`, and exported config `msm_hdmi_phy_8960_cfg`.
- Dependencies: `hdmi_phy_write()` and register definitions for `REG_HDMI_8960_PHY_REG*`.
- Integration role: plugs into the generic PHY driver through `msm_hdmi_phy_8960_cfg`, including one regulator (`core-vdda`) and one clock (`slave_iface`).
- Risks: hard-coded magic values with no rate-specific branching except a debug print; correctness is entirely board/SoC-specific.
- Study notes: unlike newer PHYs, this path does not implement a separate CCF PLL clock here; the generic driver pairs it with `msm_hdmi_pll_8960_init()` from another file.

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy_8996.c`
- Purpose: full 8996 HDMI PLL/PHY clock implementation using CCF, with dynamic calculation of VCO/post-dividers and detailed per-lane programming.
- Important symbols: `struct hdmi_pll_8996`, `struct hdmi_8996_phy_pll_reg_cfg`, `pll_get_post_div()`, `pll_calculate()`, `hdmi_8996_pll_set_clk_rate()`, `hdmi_8996_pll_prepare()`, and `msm_hdmi_pll_8996_init()`.
- Dependencies: clock framework, MMIO regions `hdmi_pll` and `hdmi_tx_l[0-3]`, `platform_get_drvdata()` to reach `struct hdmi_phy`, and many PHY/PLL register constants from `hdmi.h`.
- Integration role: provides the pixel clock source for the 8996 HDMI PHY and registers an OF clock provider named `hdmipll`. The file also exports `msm_hdmi_phy_8996_cfg` for resource names.
- Risks: dense numeric tuning logic with threshold-dependent lane settings; any arithmetic or table mistake produces signal/lock issues rather than obvious software failure. `msm_hdmi_phy_8996_cfg` has resources only, so most actual power sequencing happens inside PLL ops, not generic `powerup/powerdown`.
- Study notes: read in layers: helper math, post-divider search, register-value derivation, then the write sequence. `recalc_rate()` reconstructs rate from lock-compare registers rather than caching requested rate.

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy_8998.c`
- Purpose: 8998-era HDMI PLL/PHY CCF implementation, similar in structure to 8996 but with different divider search, lane controls, and register model.
- Important symbols: `struct hdmi_pll_8998`, `struct hdmi_8998_phy_pll_reg_cfg`, `pll_get_post_div()`, `pll_calculate()`, `hdmi_8998_pll_set_clk_rate()`, `hdmi_8998_pll_prepare()`, and `msm_hdmi_pll_8998_init()`.
- Dependencies: same broad stack as 8996: CCF, MMIO mappings for common block and four TX lanes, DT clock provider registration, and `hdmi_phy_read/write()`.
- Integration role: clock provider and lane-programming backend for 8998 HDMI output; `msm_hdmi_phy_8998_cfg` declares regulator/clock resources.
- Risks: `recalc_rate()` just returns cached `pll->rate`, so it reflects requested software state, not hardware readback. Post-divider selection includes threshold heuristics around comparator ranges; bring-up issues here are likely hard to debug without tracing actual programmed values.
- Study notes: unlike 8996, this file stores the last programmed rate explicitly. The lane config writes are simpler but the divider search logic is more constrained.

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy_8x60.c`
- Purpose: fixed power-up/power-down sequencing for the older 8x60 HDMI PHY.
- Important symbols: `hdmi_phy_8x60_powerup()`, `hdmi_phy_8x60_powerdown()`, and `msm_hdmi_phy_8x60_cfg`.
- Dependencies: low-level PHY registers plus one pixel-clock-specific branch for `27000000`.
- Integration role: SoC-specific `powerup/powerdown` backend selected by DT via the generic PHY driver.
- Risks: programming is almost entirely magic numbers and staged power bit toggles; one wrong bit changes analog bring-up behavior.
- Study notes: this is useful for studying the older “power domain / driver / PLL / retiming” sequence before the later QSERDES-style PHYs.

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy_8x74.c`
- Purpose: fixed register sequence for 8x74/8084 HDMI PHY analog setup.
- Important symbols: `hdmi_phy_8x74_powerup()`, `hdmi_phy_8x74_powerdown()`, `msm_hdmi_phy_8x74_cfg`.
- Dependencies: `hdmi_phy_write()` and 8x74-specific register constants; requires regulators `core-vdda` and `vddio`, clocks `iface` and `alt_iface`.
- Integration role: DT-selected PHY configuration for 8x74-class platforms.
- Risks: no dynamic tuning by mode; behavior depends entirely on predefined analog values.
- Study notes: much simpler than 8996/8998; good reference for the pre-CCF-PLL generation.

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_pll_8960.c`
- Purpose: table-driven CCF clock driver for the 8960 HDMI PLL.
- Important symbols: `struct pll_rate`, `freqtbl[]`, `find_rate()`, `hdmi_pll_enable/disable/set_rate/determine_rate/recalc_rate()`, and `msm_hdmi_pll_8960_init()`.
- Dependencies: CCF, PHY MMIO, and many PLL register constants. It also reaches the paired PHY through `platform_get_drvdata()`.
- Integration role: exposes the 8960 HDMI PLL as a clock source and binds it into OF clock lookup. The table maps common HDMI pixel clocks to fixed register programming sets.
- Risks: `hdmi_pll_enable()` retries lock acquisition but returns `0` even if lock never arrives, so failure can be silent. `find_rate()` snaps requests to the closest supported table entry rather than true arbitrary rates.
- Study notes: this file is mostly legacy clock-table plumbing. Compare it with the computed 8996/8998 drivers to see the evolution from fixed rate tables to algorithmic divider search.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_atomic.c`
- Purpose: MSM-specific atomic commit tail, including async single-CRTC update scheduling aligned to vblank.
- Important symbols: `vblank_get/put()`, `lock_crtcs()/unlock_crtcs()`, `can_do_async()`, `get_crtc_mask()`, `msm_atomic_commit_tail()`, and pending timer helpers built on `msm_hrtimer_work`.
- Dependencies: DRM atomic helpers, `struct msm_kms` function table (`prepare_commit`, `flush_commit`, `wait_flush`, `complete_commit`, etc.), per-CRTC commit locks, kthread workers, and tracepoints.
- Integration role: bridge between DRM atomic core and KMS-specific hardware flush/wait semantics. Async path is limited to cursor/async updates on one active CRTC with no connector or modeset changes.
- Risks: correctness depends on `pending_crtc_mask` and per-CRTC locking matching hardware capabilities. Async requests that miss the vblank-start calculation fall back to synchronous flush. This file is timing-sensitive rather than algorithmically complex.
- Study notes: follow the two paths separately: normal synchronous commit and deferred async commit via `msm_atomic_async_commit()`. The tracepoints map directly onto these phases.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_atomic_trace.h`
- Purpose: tracepoint definitions for MSM atomic commit phases.
- Important symbols: `TRACE_EVENT` declarations for `msm_atomic_commit_tail_start/finish`, `msm_atomic_async_commit_start/finish`, `msm_atomic_wait_flush_start/finish`, and `msm_atomic_flush_commit`.
- Dependencies: Linux tracepoint infrastructure and the include-path convention via `TRACE_INCLUDE_PATH ../../drivers/gpu/drm/msm`.
- Integration role: low-overhead instrumentation consumed by `msm_atomic.c`.
- Risks: ABI is the tracepoint field layout; changing names/fields impacts tracing tools.
- Study notes: all events currently only expose `async` and/or `crtc_mask`, so trace granularity is intentionally coarse.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_atomic_tracepoints.c`
- Purpose: tracepoint instantiation unit.
- Important symbols: `#define CREATE_TRACE_POINTS` and inclusion of `msm_atomic_trace.h`.
- Dependencies: standard Linux tracepoint generation pattern.
- Integration role: ensures exactly one translation unit emits the tracepoint definitions.
- Risks: minimal; mostly build-structure glue.
- Study notes: useful only as the required companion to the header.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_debugfs.c`
- Purpose: debugfs surface for GPU state dumps, KMS snapshots, framebuffer listings, GEM/MM stats, shrinker control, devfreq tuning, and fault-injection helpers.
- Important symbols: `msm_gpu_open/show/release()`, `msm_fb_show()`, `msm_kms_open/show/release()`, `shrink_*`, `stall_reenable_time_get()`, `msm_gem_show()`, `msm_mm_show()`, `msm_debugfs_init()`, and `msm_debugfs_late_init()`.
- Dependencies: `CONFIG_DEBUG_FS`, DRM debugfs helpers, runtime PM, GPU/KMS-specific snapshot helpers, fault-inject framework, and internal GEM/debug modules.
- Integration role: operator and test instrumentation layer; many entries are conditional on GPU or KMS presence.
- Risks: snapshot paths touch live hardware/state and rely on multiple locks. `msm_gpu_open()` calls `pm_runtime_get_sync()` without explicit return-value handling in the visible code. User-triggered `shrink` and fault injection can intentionally perturb the driver.
- Study notes: this file is mostly observability plumbing. The split is “GPU debugfs”, “KMS debugfs”, and “other generic knobs”.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_debugfs.h`
- Purpose: tiny debugfs declaration header.
- Important symbols: `msm_debugfs_init()` declaration under `CONFIG_DEBUG_FS`.
- Dependencies: compile-time config only.
- Integration role: lets driver registration wire debugfs without pulling implementation details.
- Risks: none beyond callers needing their own `#ifdef` or alternate stubs elsewhere.
- Study notes: the real optional stubs for some debugfs helpers live in `msm_drv.h`, not here.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_drv.c`
- Purpose: core MSM DRM driver entry point: device init/uninit, component binding, per-file context setup, IOCTL dispatch, module params, and registration of display/GPU subdrivers.
- Important symbols: `msm_drm_init()/msm_drm_uninit()`, `msm_open()/msm_postclose()`, `msm_context_vm()`, all `msm_ioctl_*` handlers, `msm_driver/msm_kms_driver/msm_gpu_driver`, `add_mdp_components()`, `add_gpu_components()`, `msm_drv_probe()`, `msm_gpu_probe()`, and module init/exit registration.
- Dependencies: DRM core, GEM helpers, submitqueue/GPU/KMS subsystems, OF graph/component framework, runtime DMA mask setup, and many helper modules declared in `msm_drv.h`.
- Integration role: top-level composition layer tying together KMS, GPU, memory management, and UAPI. It supports combined DRM device mode and split GPU/KMS mode via `separate_gpu_kms`.
- Risks: lazy GPU loading means some IOCTLs fail with `-ENXIO` until a client opens the device. Component discovery is intentionally broad and only adds the first matching GPU node. Metadata UAPI is capped at 128 bytes and depends on object locking discipline.
- Study notes: for UAPI research, focus on `msm_ioctl_gem_info`, `wait_fence`, submitqueue ioctls, and version comments. For platform bring-up, focus on component matching and `msm_disp_drv_should_bind()` policy.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_drv.h`
- Purpose: central internal header for MSM DRM, collecting shared structs, helper macros, subsystem declarations, and inline locking/timing helpers.
- Important symbols: `struct msm_drm_private`, `struct msm_hrtimer_work`, `UERR`, `DBG`, `FIELD`, `timeout_to_jiffies()`, feature-conditional registration stubs, and many forward declarations for KMS/GPU/HDMI/DSI/DP/GEM subsystems.
- Dependencies: broad Linux/DRM internal headers, plus optional subsystem configs.
- Integration role: the contract surface between most files in this driver subtree.
- Risks: lock-order and resource-lifetime assumptions are encoded here indirectly through helpers and structure comments; misuse elsewhere can be subtle. `struct msm_drm_private` mixes GPU, KMS, memory accounting, debugfs, and stall-on-fault state, so it is the key shared state object.
- Study notes: read the comments on LRUs, fault-stall fields, and helper macros; they explain the driver’s intended invariants better than many call sites do.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_dsc_helper.h`
- Purpose: tiny common DSC math helper for MSM display code.
- Important symbols: `msm_dsc_get_bytes_per_line()`.
- Dependencies: `struct drm_dsc_config` and DRM DSC helper headers.
- Integration role: shared inline used by timing-engine/DSI/DP code to derive compressed bytes-per-line before interface-specific conversion.
- Risks: minimal; correctness is only as good as `slice_count` and `slice_chunk_size` in the supplied DSC config.
- Study notes: this helper deliberately stops short of interface-specific pclk calculations.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_fb.c`
- Purpose: MSM framebuffer wrapper around DRM GEM framebuffers, including format validation, scanout pinning, dirtyfb gating, and stolen-fb allocation.
- Important symbols: `struct msm_framebuffer`, `msm_framebuffer_prepare()/cleanup()`, `msm_framebuffer_iova()`, `msm_framebuffer_create()`, `msm_framebuffer_init()`, and `msm_alloc_stolen_fb()`.
- Dependencies: DRM framebuffer helpers, MSM GEM helpers, KMS VM (`priv->kms->vm`), and `mdp_get_format()` for format/modifier validation.
- Integration role: creates scanout-capable framebuffers and manages per-plane IOVA pinning for display use.
- Risks: prepare/cleanup is reference-counted via `prepare_count`; failures during first prepare rely on caller cleanup conventions rather than local unwind. Dirtyfb is skipped unless at least one attached plane requested it. `MSM_BO_NO_SHARE` buffers are explicitly rejected for KMS VM mapping.
- Study notes: there are two layers of validation: DRM format metadata and MSM display-format lookup. `msm_framebuffer_iova()` adds per-plane offsets after pinning.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_fbdev.c`
- Purpose: fbdev emulation on top of the DRM/KMS path.
- Important symbols: module param `fbdev`, `msm_fbdev_mmap()`, `msm_fbdev_fb_destroy()`, `msm_fbdev_fb_dirty()`, and `msm_fbdev_driver_fbdev_probe()`.
- Dependencies: DRM fb-helper, PRIME mmap, MSM framebuffer/GEM helpers, and KMS VM for scanout IOVA pinning.
- Integration role: legacy console/userspace compatibility layer that allocates a simple scanout buffer, maps it to CPU, and hooks standard `fb_ops`.
- Risks: relies on the fb-helper lifecycle to release pinned/mapped resources correctly. Damage propagation only happens when clip rectangles are non-empty and framebuffer dirty callback exists.
- Study notes: the path allocates a “stolen” scanout BO when possible, falling back to a regular BO. Pitch alignment still follows MSM display rules via `align_pitch()` indirectly.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_fence.c`
- Purpose: MSM-specific `dma_fence` timeline implementation plus deadline-triggered devfreq boosting.
- Important symbols: `struct msm_fence_context`, `msm_fence_context_alloc/free()`, `msm_fence_completed()`, `msm_update_fence()`, `msm_fence_alloc()`, `msm_fence_init()`, and fence ops including `set_deadline`.
- Dependencies: `dma_fence`, hrtimer, kthread work, and GPU devfreq boost helper `msm_devfreq_boost()`.
- Integration role: per-ring fence timeline backing submit completion and wait operations. Deadlines let userspace hint urgency so the driver can boost clocks shortly before expected completion.
- Risks: the file comment already notes weak handling of multiple simultaneous deadlines; it tracks only the nearest time and a monotonic `next_deadline_fence`. Lifetime requirements for timer/work cancellation are outside the visible snippet.
- Study notes: `completed_fence` is a cached CPU-side value, while `fenceptr` is the GPU-written write-combine completion word; the fast-path check uses both.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_fence.h`
- Purpose: definitions and helpers for MSM fence contexts and sequence comparisons.
- Important symbols: `struct msm_fence_context`, declarations for alloc/update/init helpers, and `fence_before()/fence_after()` rollover-safe comparisons.
- Dependencies: `msm_drv.h` and kernel timing/work primitives via that header.
- Integration role: shared fence ABI inside the driver, especially ringbuffer submission and wait paths.
- Risks: `last_fence` and `completed_fence` are 32-bit and intentionally rely on signed-difference rollover math.
- Study notes: comments explain the deadline fields and why the timeline starts near `0xffffff00` to flush rollover bugs early.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gem.c`
- Purpose: main GEM object implementation: allocation, shmem backing pages, sg-table creation, LRU accounting, VM/IOMMU mappings, pin/unpin, vmap, purge/evict, mmap faults, import helpers, debug description, and kernel/internal allocation helpers.
- Important symbols: `struct msm_gem_object` accessors via `to_msm_bo()`, `msm_gem_new()/new_handle()`, `get_pages()/put_pages()`, `msm_gem_get_and_pin_iova*()`, `msm_gem_set_iova()`, `msm_gem_get/put_vaddr()`, `msm_gem_madvise()`, `msm_gem_purge()/evict()`, `msm_gem_fault()`, and `msm_gem_free_object()`.
- Dependencies: shmem-backed DRM GEM, `drm_gpuvm`, `drm_exec`, dma-resv locking, IOMMU/MMU helpers, LRU helpers, PRIME, and optional KMS VM state.
- Integration role: this is the memory-management core for both display and GPU paths. It mediates between userspace handles, kernel-managed or userspace-managed VMs, CPU mappings, and IOMMU mappings.
- Risks: lock discipline is complex and critical. The code mixes object locks, VM locks, LRU lock, dma-resv fences, and lazy VMA teardown via `vma_ref`. `MSM_BO_NO_SHARE` changes `obj->resv` ownership semantics, which is subtle but central. Purge/evict behavior differs for imported vs native buffers and for KMS vs per-process VMs.
- Study notes: the best reading order is allocation/LRU, then backing pages, then VMA/IOVA helpers, then CPU vmap/madvise, then free/import/export interactions. The comments around `vma_ref`, `msm_gem_assert_locked()`, and VM teardown are unusually informative.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gem.h`
- Purpose: internal GEM/VM/VMA API and structure definitions.
- Important symbols: `struct msm_gem_vm`, `struct msm_gem_vma`, `struct msm_gem_object`, `struct msm_gem_submit`, lock helpers (`msm_gem_lock*`, `msm_gem_lock_vm_and_obj()`), purgeability helpers, and exported prototypes for mapping/pinning/vmap/submit paths.
- Dependencies: `drm_gpuvm`, `drm_exec`, scheduler types, MMU abstractions, fence context types, and `msm_drv.h`.
- Integration role: the semantic contract for MSM memory management. It documents managed vs userspace-managed VMs, VMA lifetime, object state fields, and submit BO tracking.
- Risks: many invariants are only enforced by comments and helper usage. Misunderstanding `vma_ref`, `madv`, `pin_count`, or VM-managed vs user-managed behavior will create lifetime bugs.
- Study notes: the comments on `struct msm_gem_vm` and `struct msm_gem_object` are key to understanding why this driver layers `drm_gpuvm_bo`/`drm_gpuva` over GEM objects.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gem_prime.c`
- Purpose: PRIME dma-buf import/export glue for MSM GEM objects.
- Important symbols: `msm_gem_prime_get_sg_table()`, `msm_gem_prime_vmap/vunmap()`, custom dma-buf ops `msm_gem_prime_dmabuf_ops`, `msm_gem_prime_import()`, `msm_gem_prime_import_sg_table()`, `msm_gem_prime_export()`, and `msm_gem_prime_pin/unpin()`.
- Dependencies: DRM PRIME helpers, dma-buf core, and MSM GEM pin/vmap helpers.
- Integration role: allows GEM buffers to cross driver boundaries while preserving MSM-specific restrictions like `MSM_BO_NO_SHARE` and KMS VMA lifetime tracking.
- Risks: export/import of `MSM_BO_NO_SHARE` is explicitly blocked. Export increments `vma_ref` so KMS VM mappings survive dma-buf lifetime; forgetting that relationship elsewhere would break imported/displayed buffer handling.
- Study notes: self-import fast-path returns the original GEM object when the dma-buf came from the same driver/device, avoiding redundant wrapping.
