## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

Partial generated-style hardware register mask header for AMD GC 11.5.0 GPU blocks. This chunk defines C preprocessor constants for bitfield shifts and masks, mostly in the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. It contains no executable logic, types, functions, or includes in the visible portion.

Purpose: provide register-field metadata used by AMD DRM driver code to compose, decode, or patch 32-bit register values for graphics-core hardware. The visible chunk covers depth buffer/debug controls, color buffer/backend controls, graphics bus/address configuration, GCEA arbitration and memory fabric controls, SPI throttling, and RMI/UTCL1 status/control fields.

Important symbol families:
- `DB_DEBUG2` through `DB_DEBUG7`, `DB_EXCEPTION_CONTROL`, `DB_*STUTTER_CONTROL`, `DB_FIFO_DEPTH*`, `DB_WATERMARKS`, `DB_LAST_OF_BURST_CONFIG`: depth buffer debug, cache, FIFO, watermark, panic/exception, and burst behavior fields.
- `CC_RB_*`, `GB_ADDR_CONFIG`, `GB_BACKEND_MAP`, `GB_GPU_ID`: render backend redundancy/disablement, backend mapping, GPU address topology, and GPU ID fields.
- `CB_HW_CONTROL*`, `CB_DCC_CONFIG*`, `CB_HW_MEM_ARBITER_{RD,WR}`, `CB_CACHE_EVICT_POINTS`: color buffer behavior, DCC/cache settings, blend and hazard controls, memory arbitration, and eviction thresholds.
- `GCEA_*`: extensive register fields for `gc_gceadec`, `gc_gceadec2`, and `gc_gceadec3` address blocks, covering DRAM/IO client-to-group maps, group-to-VC maps, lazy accumulation, CAM controls, priority/urgency/quantum coefficients, SDP arbitration, credits, reserves, MAM controls, EDC counters, probe/error status, and request control.
- `SPI_PQEV_CTRL`, `SPI_EXP_THROTTLE_CTRL`: SPI queue/event scanning and export throttling configuration.
- `RMI_*`: RMI general control/status, subblock FIFO/status counters, crossbar config, probe pop logic, XNACK/UTCL1 controls, and demux control.

Dependencies and integration role: downstream code can include this header alongside matching register-address headers to avoid hard-coded bit positions. These macros are ABI/binary-tooling relevant because the numeric masks must match hardware register layouts exactly; generated names encode hardware block, register, and field identity.

Risks:
- Values are literal hardware contracts; an incorrect mask or shift can silently corrupt unrelated register fields.
- Some visible masks use high bits such as `0x80000000L`; consumers should use unsigned-width-safe operations when composing values.
- Several fields are named `RESERVED`, `SPARE`, or debug-disable controls. Driver code should avoid changing them unless backed by hardware documentation or known workarounds.
- The chunk begins and ends mid-file, so include guards, license, helper macros, and adjacent register definitions are not visible here.

Study notes:
- Treat each register as a 32-bit field map: use `FIELD_MASK` to clear/isolate bits and `FIELD__SHIFT` to position values.
- Repeated patterns show hardware symmetry: read/write versions, DRAM/IO versions, group0-3 coefficients, VC0-7 reserve fields, and CID0-31 maps.
- Address-block comments such as `gc_gceadec`, `gc_gceadec2`, `gc_gceadec3`, `gc_spipdec2`, and `gc_rmi_rmidec` are useful landmarks for mapping these macros back to hardware functional units.
