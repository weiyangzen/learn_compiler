## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_0_default.h`
- Purpose: defines reset/default values for the SDMA1 v4.0 register block. It is data-only: every symbol is `mmSDMA1_*_DEFAULT`, with no logic.
- Important symbols/configuration: defaults cover global control (`POWER_CNTL`, `CLK_CTRL`, `CNTL`, `CHICKEN_BITS`, `GB_ADDR_CONFIG`), translation/cache state (`UTCL1_*`), diagnostics (`STATUS*`, `ERROR_LOG`, `PERFMON_CNTL`), and per-engine queue state for `GFX`, `PAGE`, `RLC0`, and `RLC1`.
- Notable visible defaults: `mmSDMA1_CNTL_DEFAULT` is `0x2` (only the bit matching `UTC_L1_ENABLE` is set in the visible mask file); ring and IB base/rptr/wptr registers default to zero; `*_RB_CNTL_DEFAULT` values leave rings effectively unconfigured at reset; `VERSION_DEFAULT` is `0x00000400`; `ID_DEFAULT` is `0x1`.
- Dependencies/integration role: paired with the matching offset and shift/mask headers, this gives software enough information to compare hardware state against reset state, initialize queues, and validate expected power/VM/cache configuration for SDMA1 v4.0.
- Risks: these constants are revision-specific and numerous; using them with the wrong offset map or wrong ASIC stepping would silently program incorrect hardware state. Many defaults are nonzero control bitfields, so treating “reset” as “all zeros” would be wrong.
- Study notes: the repeated `GFX`/`PAGE`/`RLC0`/`RLC1` patterns show four queue-context families with near-identical register sets; compare their defaults when tracing context-switch or ring bring-up logic elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_0_offset.h`
- Purpose: defines the MMIO register offsets for the SDMA1 v4.0 block, relative to the stated base address `0x5180`. Each register also gets a `_BASE_IDX`, always `0` in this file.
- Important symbols/configuration: the file is organized into a common/global region (`0x0000`-`0x0061`) and repeated queue regions for `GFX` (`0x0080`+), `PAGE` (`0x00e0`+), `RLC0` (`0x0140`+), and `RLC1` (`0x01a0`+). The register names mirror the default and mask headers exactly.
- Dependencies: intended to be used with the matching `sdma1_4_0_sh_mask.h` for field packing/unpacking and `sdma1_4_0_default.h` for reset-state expectations. On its own it only locates registers.
- Integration role: this is the address map that low-level AMDGPU/DRM code would use to build read/write operations against SDMA1 v4.0 registers and queue state.
- Risks: offset maps are ABI-like for hardware access; mixing this header with another SDMA generation would corrupt accesses. The sparse numbering and gaps mean consumers must use named constants, not assumptions about contiguity.
- Study notes: the identical naming across queue families makes it easy to see the hardware model: one shared control block plus several per-context ring/IB engines.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_0_sh_mask.h`
- Purpose: defines per-register field layout for SDMA1 v4.0 using `__SHIFT` and `_MASK` macros. This is the semantic companion to the offset file.
- Important symbols/configuration: it covers virtualization and VM controls (`VM_CNTL`, `ACTIVE_FCN_ID`, `VF_ENABLE`, `VIRT_RESET_REQ`), power/clock gating (`POWER_CNTL`, `CLK_CTRL`, `ULV_CNTL`), UTCL1 translation/cache/invalidation state, error/EDC/perf counters, and the queue-control/status fields repeated for `GFX`, `PAGE`, `RLC0`, and `RLC1`.
- Particularly useful fields: `SDMA1_CNTL__*` exposes trap, sem-wait interrupt, preemption, and auto-context-switch bits; `SDMA1_STATUS_REG__*` and `SDMA1_STATUS1_REG__*` expose detailed engine-idle/backpressure state; `SDMA1_*_RB_CNTL__*` and `SDMA1_*_IB_CNTL__*` define the core ring and indirect-buffer programming model.
- Dependencies/integration role: consumers combine these masks with the offset constants to encode register writes and decode status/debug state. The `CONTEXT_REG_TYPE*` and `PUB_REG_TYPE*` bitmaps also describe register-class groupings that likely matter for save/restore or virtualization logic.
- Risks: there are many reserved bits and mechanically repeated fields; incorrect shift/mask use can write undefined bits or misdecode status. Several address fields are aligned (`SHIFT` > 0 with low bits masked off), so raw addresses must be pre-aligned.
- Study notes: the queue register schemas are almost structurally identical across `GFX`, `PAGE`, `RLC0`, and `RLC1`; once one family is understood, the others mostly follow by substitution.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_offset.h`
- Purpose: defines the MMIO offset map for a newer SDMA1 revision, v4.2.2, relative to base address `0x6180`.
- Important symbols/configuration: the common/global block is mostly similar to v4.0, but the visible map adds `mmSDMA1_GPU_IOV_VIOLATION_LOG2` and expands queue families beyond `RLC1` to `RLC2` through `RLC7`. Queue regions are also renumbered compared with v4.0.
- Key visible differences from `sdma1_4_0_offset.h`: different base address, shifted `PAGE`/`RLC*` offsets, extra IOV logging register, and many more RLC queue instances. That indicates a materially different hardware register layout, not a cosmetic rename.
- Dependencies/integration role: this header would be the correct address map for software targeting SDMA1 v4.2.2 hardware. In this prompt subset it stands alone as an offset file; matching defaults/field masks for the new registers are not shown.
- Risks: this file is not interchangeable with the v4.0 offset header. Reusing old queue offsets or assuming only `RLC0/RLC1` exist would miss registers or hit the wrong ones.
- Study notes: the expansion from `RLC0-1` to `RLC0-7` is the main architectural signal in this file. When studying version-specific driver logic, this is the strongest clue that queue/context scaling changed across revisions.
