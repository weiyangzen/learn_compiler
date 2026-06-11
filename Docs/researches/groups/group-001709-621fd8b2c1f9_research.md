## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a2xx_gpu.c`
- **Purpose:** Implements the Adreno A2xx DRM/MSM backend: command submission, hardware bring-up, MMU programming hooks, IRQ handling, hang recovery, idle polling, state capture, and object lifecycle.
- **Important symbols/config:** `a2xx_submit()` emits `CP_INDIRECT_BUFFER_PFD`, fence writeback, `CP_WAIT_FOR_IDLE`, and interrupt packets; `a2xx_hw_init()` programs MMU/VA range, interrupt masks, GMEM size, PM4/PFP microcode, and protected mode; `a2xx_me_init()` sets ME register windows and shader start addresses with A225-specific values; `a2xx_gpu_funcs` wires the family into generic `msm_gpu`/`adreno_gpu`.
- **Dependencies/integration:** Relies on generic adreno helpers (`adreno_hw_init`, `adreno_flush`, `adreno_idle`, `adreno_recover`, `adreno_gpu_init`), the custom A2xx GPUMMU (`a2xx_gpummu_*`), XML register definitions, firmware blobs in `adreno_gpu->fw[]`, and the DRM submission/ringbuffer model.
- **Risks/study notes:** Many register values are hard-coded and chip-revision-sensitive; protection support is disabled dynamically for “legacy” PM4 firmware (`ptr[1] == 0`); IRQ handling mostly logs and acks faults rather than decoding deeply; register dump lists (`a200_registers`, `a220_registers`, `a225_registers`) are ABI-relevant for debug/coredump coverage.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a2xx_gpu.h`
- **Purpose:** Declares the A2xx-specific GPU wrapper and GPUMMU entry points.
- **Important symbols/config:** `struct a2xx_gpu` extends `adreno_gpu` with `pm_enabled` and `protection_disabled`; `to_a2xx_gpu()` is the standard downcast helper; exports `a2xx_gpu_funcs`, `a2xx_gpummu_new()`, and `a2xx_gpummu_params()`.
- **Dependencies/integration:** Pulls in `adreno_gpu.h` plus `a2xx.xml.h` for register/packet definitions; the `#undef ROP_COPY/ROP_XOR` workaround suggests header namespace collisions from framebuffer headers.
- **Risks/study notes:** The header is intentionally thin; most behavior is encoded in register XML and the GPUMMU implementation. `pm_enabled` is visible here but not exercised in the provided source, so its semantics likely live elsewhere.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a2xx_gpummu.c`
- **Purpose:** Implements the legacy A2xx GPU MMU as a software-managed page table backed by DMA-coherent memory.
- **Important symbols/config:** Fixed VA layout via `GPUMMU_VA_START`, `GPUMMU_VA_RANGE`, `GPUMMU_PAGE_SIZE`, `TABLE_SIZE`; `a2xx_gpummu_map()` writes PTEs with simple read/write permission bits; `a2xx_gpummu_params()` exposes table base and translation-error slot to HW init.
- **Dependencies/integration:** Uses `msm_mmu` ops, Linux DMA APIs, scatterlist page iteration, and direct register invalidation through `REG_A2XX_MH_MMU_INVALIDATE`; created from `a2xx_create_vm()` in `a2xx_gpu.c`.
- **Risks/study notes:** Mapping logic ignores `len` during population and walks the whole DMA sg page iterator; `off != 0` only triggers `WARN_ON`, not enforcement; no explicit bounds checks against the fixed VA aperture; every map/unmap immediately invalidates the entire MMU/TC, so batching/perf is limited.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a3xx_catalog.c`
- **Purpose:** Static catalog mapping A3xx chip IDs to firmware, GMEM size, revision metadata, and function table.
- **Important symbols/config:** `a3xx_gpus[]` entries choose PM4/PFP firmware (`a300_*`, `a330_*`), `revn`, `gmem`, inactive timeout, and `a3xx_gpu_funcs`; `DECLARE_ADRENO_GPULIST(a3xx)` exports the table to core probe logic.
- **Dependencies/integration:** Consumed by common adreno enumeration code; depends on chip ID matching macros and `a3xx_gpu_funcs`.
- **Risks/study notes:** Table order and revision tagging matter when chip IDs overlap conceptually; this file is pure data, so firmware selection bugs or wrong GMEM sizing usually trace back here first.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a3xx_gpu.c`
- **Purpose:** Implements the Adreno A3xx runtime: ring submission, per-chip hardware init, IRQ/recovery, perf counters, OCMEM setup, and init/destruction.
- **Important symbols/config:** `A3XX_INT0_MASK` selects fault/retire IRQs; `a3xx_hw_init()` programs VBIF/RBBM/UCHE/CP protection based on exact GPU revision, loads PM4/PFP, and enables perf counters; `perfcntrs[]` exposes SP counters; `a3xx_gpu_busy()` samples busy cycles; `a3xx_gpu_init()` optionally allocates OCMEM and ICC bandwidth.
- **Dependencies/integration:** Strongly depends on `adreno_is_a305/a320/a330...` helpers, XML register definitions, OCMEM helpers, ICC interconnect APIs, and generic adreno init/recovery/state capture.
- **Risks/study notes:** The init path is revision-fragmented and hard-coded; `a3xx_irq()` is still `// TODO` beyond ack/retire, so fault decoding is minimal; only a small perf-counter set is enabled; OCMEM and ICC setup are part of functional bring-up, not optional optimizations.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a3xx_gpu.h`
- **Purpose:** Declares the A3xx GPU wrapper and exported function table.
- **Important symbols/config:** `struct a3xx_gpu` extends `adreno_gpu` with `struct adreno_ocmem ocmem`; `to_a3xx_gpu()` is the downcast helper; exports `a3xx_gpu_funcs`.
- **Dependencies/integration:** Includes `adreno_gpu.h` and `a3xx.xml.h`; the OCMEM field matches the allocation/cleanup paths in `a3xx_gpu.c`.
- **Risks/study notes:** This header mainly documents that A3xx may source GMEM from OCMEM; actual OCMEM policy is revision-specific in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a4xx_catalog.c`
- **Purpose:** Static catalog for A4xx device IDs, firmware selection, GMEM sizing, and dispatch into `a4xx_gpu_funcs`.
- **Important symbols/config:** `a4xx_gpus[]` covers A405/A420/A430 with shared `a420_*` firmware names, per-chip `revn`, GMEM size, and inactive timeout; `DECLARE_ADRENO_GPULIST(a4xx)` exports the list.
- **Dependencies/integration:** Used by common adreno detection/probe.
- **Risks/study notes:** Since multiple chips share firmware names, problems on one part may still trace to per-chip init logic rather than firmware mismatch.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a4xx_gpu.c`
- **Purpose:** Implements A4xx submission, clock-gating programming, hardware init, PM hooks, recovery, IRQ handling, timestamp/busy sampling, and GPU init.
- **Important symbols/config:** `a4xx_submit()` uses `CP_INDIRECT_BUFFER_PFE`; `a4xx_enable_hwcg()` programs a large family/revision-specific HW clock-gating matrix; `a4xx_hw_init()` sets VBIF, UCHE trap base, CP protection, GMEM base, microcode, and interrupts; `a4xx_pm_suspend()/resume()` add A430-specific power-domain handling; `a4xx_gpu_funcs` exposes timestamp support.
- **Dependencies/integration:** Uses generic adreno bring-up plus OCMEM allocation, ICC bandwidth APIs, XML registers, and `adreno_is_a405/a420/a430` feature branching.
- **Risks/study notes:** A430 PM resume spins until a power bit appears with no explicit timeout in the visible loop; clock-gating and ECO programming are revision-sensitive; optional OCMEM interconnect path is treated as nullable, so correctness depends on the ICC API handling that case.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a4xx_gpu.h`
- **Purpose:** Declares the A4xx GPU wrapper and exported function table.
- **Important symbols/config:** `struct a4xx_gpu` extends `adreno_gpu` with `adreno_ocmem`; `to_a4xx_gpu()` provides the cast; exports `a4xx_gpu_funcs`.
- **Dependencies/integration:** Includes `adreno_gpu.h` and `a4xx.xml.h`; matches the OCMEM lifecycle in `a4xx_gpu.c`.
- **Risks/study notes:** Like A3xx, this header’s main signal is that A4xx tracks OCMEM/GMEM state in the family wrapper.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_catalog.c`
- **Purpose:** Static catalog for A5xx SKUs with firmware, quirks, GMEM size, zap shader name, and inactive timeout.
- **Important symbols/config:** `a5xx_gpus[]` covers A505 through A540; entries add quirk flags such as `ADRENO_QUIRK_TWO_PASS_USE_WFI`, `ADRENO_QUIRK_LMLOADKILL_DISABLE`, and `ADRENO_QUIRK_FAULT_DETECT_MASK`; A530/A540 add GPMU firmware and zap firmware.
- **Dependencies/integration:** Probe-time data consumed by adreno core and `a5xx_gpu_funcs`.
- **Risks/study notes:** Quirk bits materially alter init and fault behavior in `a5xx_gpu.c`; some low-end parts reuse A530 PM4/PFP firmware while differing heavily in runtime setup.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_debugfs.c`
- **Purpose:** Adds A5xx-specific debugfs views for CP state and a privileged manual reset path.
- **Important symbols/config:** `pfp_print()`, `me_print()`, `meq_print()`, and `roq_print()` dump indexed hardware state; `a5xx_debugfs_list[]` wires them into DRM debugfs; `reset_set()` tears down cached firmware/BO state, marks `needs_hw_init`, and forces `recover()`.
- **Dependencies/integration:** Uses DRM debugfs helpers, runtime PM, GEM pin/unpin APIs, and internal `a5xx_gpu` firmware BO fields.
- **Risks/study notes:** The reset path intentionally bypasses strong quiescing and acknowledges that resetting an active GPU is destructive; it requires `CAP_SYS_ADMIN` but still mutates live runtime state, so it is strictly a debug/repair hook.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_gpu.c`
- **Purpose:** Core A5xx implementation covering submission, lockless/preemptive ring scheduling, firmware BO loading, zap shader boot, hardware init, power/resume helpers, crashdump/state capture, fault handling, and lifecycle.
- **Important symbols/config:** `a5xx_submit()` emits preemption/protected-mode setup, 64-bit IB packets, fence writeback, and `CP_CONTEXT_SWITCH_YIELD`; `a5xx_flush()` optionally injects `CP_WHERE_AM_I` and updates live `WPTR`; `a5xx_hw_init()` is the main register programming path for VBIF, UCHE, CP protect, 64-bit address mode, quirks, HWCG, preemption, GPMU, and secure-mode exit; `a5xx_gpu_state_get_hlsq_regs()` uses the CP crashdumper to scrape HLSQ/SP/TP aperture registers that CPUs cannot normally read.
- **Dependencies/integration:** Depends on `a5xx_preempt.*`, `a5xx_power.c`, `msm_gem` BO helpers, SMMU fault hooks, QCOM SCM zap-shader control, OPP/NVMEM speed-bin logic, firmware blobs, and the generic adreno recovery/state framework.
- **Risks/study notes:** `a5xx_submit_in_rb()` reuses loop variable `i` for both command iteration and dword copy, which is easy to misread and is brittle; preemption is automatically disabled if microcode lacks `WHERE_AM_I`; interrupt handling is much richer than older generations and is the main place to study real fault surfaces (`RBBM`, `CP`, `UCHE`, hang-detect, GPMU).

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_gpu.h`
- **Purpose:** Defines the A5xx family wrapper, preemption record ABI, helper APIs, and preemption state machine.
- **Important symbols/config:** `struct a5xx_gpu` adds firmware BO/iova fields, GPMU state, current/next ring, per-ring preemption buffers, `last_seqno`, shadow RPTR buffer, and `has_whereami`; `enum preempt_state` documents the lockless state machine; `struct a5xx_preempt_record` is the CPU/CP shared context-switch record; helpers include `shadowptr()`, `spin_usecs()`, `a5xx_in_preempt()`.
- **Dependencies/integration:** Shared by `a5xx_gpu.c`, `a5xx_power.c`, and `a5xx_preempt.c`; structure layout is effectively ABI with the CP microcode.
- **Risks/study notes:** Preemption record constants (`A5XX_PREEMPT_RECORD_MAGIC`, 64 KiB record size, counter append area) are hardware/microcode contracts, not arbitrary driver choices; mistakes here would corrupt context switching rather than cause simple software failures.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_power.c`
- **Purpose:** Handles A5xx GPMU firmware packaging, limits-management setup, thermal/power-collapse configuration, and GPMU startup.
- **Important symbols/config:** `a530_lm_setup()` and `a540_lm_setup()` populate AGC/GPMU shared-message RAM using OPP-derived voltage/frequency data; `a5xx_gpmu_ucode_init()` parses `ADRENO_FW_GPMU` and converts its payload into PKT4 writes in a GPU BO; `a5xx_power_init()` sequences LM setup, SP/TP power collapse, GPMU boot, and LM enable.
- **Dependencies/integration:** Uses `dev_pm_opp` for voltage lookup, `a5xx_flush()/a5xx_idle()` for firmware loading through the CP, and A5xx-specific GPMU registers/message layout.
- **Risks/study notes:** Many thresholds and sequence tables are hard-coded magic values; `_get_mvolts()` returns `0` if an OPP lookup fails and callers do not validate that explicitly; GPMU firmware parsing fails silently for malformed blobs by just returning early, which degrades features rather than crashing.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_preempt.c`
- **Purpose:** Implements A5xx multi-ring preemption: ring selection, state transitions, timer-based timeout detection, hardware restore-address programming, IRQ completion, and preemption-record allocation.
- **Important symbols/config:** `try_preempt_state()` / `set_preempt_state()` manage the atomic state machine; `get_next_ring()` picks the highest-priority non-empty ring; `a5xx_preempt_trigger()` arms hardware preemption and watchdog timer; `a5xx_preempt_irq()` finalizes ring switch; `preempt_init_ring()` allocates per-ring preemption and counter buffers and seeds `a5xx_preempt_record`.
- **Dependencies/integration:** Tightly coupled to `a5xx_gpu` fields, `get_rptr()` semantics, shadow RPTR support, ring `preempt_lock`, and the CP context-switch registers programmed in `a5xx_gpu.c`.
- **Risks/study notes:** Any preemption-init failure silently degrades to `nr_rings = 1`; ring priority is fixed by ring-array order; the code is deliberately lock-minimal, so correctness depends on the documented state transitions and memory barriers.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_catalog.c`
- **Purpose:** Large data catalog for Adreno 6xx/7xx/8xx families: chip identification, firmware/zap selection, quirks, speed bins, GMEM sizing, secure register protection tables, GBIF/HWCG register lists, and power-up/IFPC/non-context restore lists.
- **Important symbols/config:** `a6xx_gpus[]`, `a7xx_gpus[]`, and `a8xx_gpus[]` are the top-level probe catalogs; `a6xx_info` payloads attach `hwcg`, `protect`, `gbif_cx`, `gmu_cgc_mode`, `prim_fifo_threshold`, BCM bandwidth metadata, and optional reglists for power-up/IFPC; `DECLARE_ADRENO_PROTECT(...)`, `DECLARE_ADRENO_GPULIST(...)`, and reglist macros turn static tables into typed descriptors.
- **Dependencies/integration:** Consumed by core adreno probe and family-specific GPU/GMU wrappers; depends on XML register headers, chip-ID/speedbin macros, and function tables like `a6xx_gpu_funcs`, `a7xx_gpu_funcs`, `a8xx_gpu_funcs`, `a6xx_gmuwrapper_funcs`.
- **Risks/study notes:** Matching is order-sensitive and sometimes disambiguated by `.machine` or `.revn`; many chips reuse firmware names but differ in quirks and restore tables; register protection coverage is a security/stability boundary, and only some tables are checked by `BUILD_BUG_ON` in `__build_asserts()`.
