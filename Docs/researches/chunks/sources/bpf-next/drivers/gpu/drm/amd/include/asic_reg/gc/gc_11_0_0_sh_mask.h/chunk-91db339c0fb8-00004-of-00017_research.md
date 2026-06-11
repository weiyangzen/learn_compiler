## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated bitfield-definition header for AMD GC 11.0.0 registers. It does not implement logic; it defines `__SHIFT` and `__MASK` macros that other DRM/AMDGPU code uses to pack, extract, and validate MMIO register fields for several hardware blocks. In this slice, the visible blocks are the tail of `TA`, then `gc_gdsdec`, `gc_rbdec`, `gc_gceadec`, and `gc_gceadec2`.

Important symbols and configuration:
- `TA_*` macros cover tessellation/addressing status and scratch fields, especially `TA_STATUS__*_BUSY*` and FIFO-empty flags for low-level pipeline-idle/polling logic.
- `GDS_*` macros describe Global Data Share control/status, protection faults, ECC/EDC counters, and DSM/error-injection controls. Notable fields include `GDS_PROTECTION_FAULT`, `GDS_VM_PROTECTION_FAULT`, `GDS_EDC_*`, `GDS_DSM_CNTL`, and `GDS_DSM_CNTL2`, which are directly relevant to fault reporting and hardware validation flows.
- `DB_*` macros cover the depth-buffer/render-backend debug and tuning surface: `DB_DEBUG[2-7]`, stutter controls, credit/watermark limits, FIFO depths, burst behavior, exception control, and clock-gating overrides. Many fields are clearly “debug/chicken bits” that can materially alter DB scheduling, compression, cache, and synchronization behavior.
- `CC_RB_*`, `GB_*`, and `CB_*` macros define render-backend redundancy/backend disable, global address config, GPU ID, and color-buffer/cache/DCC tuning. `GB_ADDR_CONFIG*` and `GB_BACKEND_MAP` are especially integration-critical because they encode topology assumptions such as pipe count, shader engines, and RB layout.
- `GCEA_*` macros define arbitration, client-to-group mapping, priority/aging/urgency, tag/credit reservation, latency sampling, MAM controls, ECC/EDC, DSM irritator/error injection, and burst throttling for DRAM/GMI/IO traffic classes. These are highly ABI-relevant because they encode exact hardware scheduling fields.

Dependencies and integration role:
- This header depends on consumers that know the register addresses and perform MMIO reads/writes; those consumers are not shown here.
- The macros are part of the hardware-programming contract between the AMDGPU driver and GC 11.0.0 silicon. They are likely used in register init tables, debug paths, fault handlers, power/perf tuning, and bring-up code.
- Because values are split into `SHIFT` and `MASK`, callers must compose writes correctly; the header itself provides no helper functions or type safety.

Risks:
- Hardware-version specificity is strict: these masks are only safe for the exact GC/IP block version implied by the file name.
- Many fields are marked `UNUSED`, `RESERVED`, `SPARE`, or are plainly debug-only/chicken-bit controls; accidental writes can cause hard-to-debug behavioral changes.
- The chunk includes many fault-injection/DSM/EDC controls (`*_ENABLE_ERROR_INJECT*`, irritator data, single-write toggles). These are dangerous outside validation or lab tooling.
- Topology/config registers like `GB_ADDR_CONFIG`, backend maps, and arbitration priorities can create silent misconfiguration if packed with the wrong shift/mask pairing.

Study notes:
- Read this file as a schema, not code: each register is represented by a cluster of `FIELD__SHIFT` and `FIELD_MASK` macros.
- Group the chunk by block: `GDS` for shared-memory/fault/ECC, `DB/CB/GB/CC_RB` for render backend and depth/color pipeline controls, `GCEA` for memory/interconnect arbitration and error tracking.
- For later source study, the most meaningful downstream usage to trace would be writes to `GDS_PROTECTION_FAULT*`, `DB_DEBUG*`, `GB_ADDR_CONFIG*`, `CB_DCC_CONFIG*`, and `GCEA_*PRI_*`/`*CREDITS*` registers, since those affect observable hardware behavior rather than just exposing counters.
