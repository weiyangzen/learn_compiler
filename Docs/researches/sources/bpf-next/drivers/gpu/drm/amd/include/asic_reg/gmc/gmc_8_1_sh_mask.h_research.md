# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h/chunk-26d8937e2617-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h/chunk-26d8937e2617-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h/chunk-26d8937e2617-00003-of-00004_research.md` |
| 4 | 786432-826799 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h/chunk-26d8937e2617-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-26d8937e2617-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h`

**Purpose:** Auto/generated-style AMD GPU register bitfield header for GMC 8.1 memory-controller hardware. It defines preprocessor constants for register field masks and bit shifts, using the pattern `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. This chunk is only metadata/macros, with no functions, structs, inline code, or runtime logic.

**Important symbols/configuration:** The visible macros cover major GMC/MC blocks: `MC_CONFIG`, `MC_ARB_*` arbitration/timing/ECC/refresh/power controls, `MC_CITF_*` client interface credits and performance/status fields, `MC_HUB_*` read/write data path controls, `MC_RPB_*` reorder/request-buffer controls, `MC_SHARED_*` channel mapping/virtualization fields, `MC_VM_*` framebuffer/aperture/L1 TLB fields, and `MC_XPB_*` crossbar/P2P routing, BAR, clock-gating, and status fields. Each field provides a mask and shift pair for register packing/extraction.

**Dependencies:** The header has only an include guard, `GMC_8_1_SH_MASK_H`, and depends on the C preprocessor. It is meant to be included by AMDGPU register programming code alongside register-address headers; the address definitions are not visible in this chunk.

**Integration role:** Driver code can use these constants to compose MMIO register values, isolate status bits, clear write-one-to-clear fields, configure memory arbitration, route GPU clients, program VM apertures/TLB controls, and tune power/clock-gating behavior for GMC 8.1 ASICs. Because this is an ABI-adjacent hardware interface layer, macro values must match silicon documentation exactly.

**Risks:** Incorrect masks or shifts can silently program the wrong hardware bits, causing memory-controller instability, hangs, bad routing, broken virtualization, incorrect VM aperture behavior, or hard-to-debug performance regressions. Reserved/debug fields are exposed as macros, so callers must avoid writing undocumented bits unless required by known hardware sequences. This chunk is incomplete and ends mid-token at `#def`, so the full file may contain additional definitions and the closing include guard not visible here.

**Study notes:** Treat repeated register families as templates: many read/write client controls share `ENABLE`, `PRESCALE`, `BLACKOUT_EXEMPT`, `STALL_MODE`, `STALL_OVERRIDE`, `MAXBURST`, and `LAZY_TIMER` fields. The most driver-relevant clusters are likely `MC_VM_*` for address/aperture/TLB setup, `MC_SHARED_*` for channel/virtualization state, `MC_HUB_*` for client request/return paths, and `MC_ARB_*` for memory timing, refresh, ECC, and arbitration policy. Use mask/shift pairs together; do not hardcode shifted literals in call sites.

### Chunk 2: `chunk-26d8937e2617-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for the GMC 8.1 memory-controller block. It contains only C preprocessor constants, mostly `*_MASK` and `*__SHIFT` pairs, used to pack and extract fields in 32-bit hardware registers. The chunk starts and ends mid-file, so include guards, provenance comments, and adjacent register definitions are not visible.

Important symbol families visible here:

- `MC_XPB_*`: crossbar/XPB client and peer-to-peer BAR configuration, flush routing, request/return credits, arbitration, FIFO monitoring, and spare/performance fields.
- `MC_XBAR_*`: memory crossbar address decode, channel remapping, credit accounting, arbitration burst limits, FIFO monitor control/result registers.
- `*_PERFCOUNTER*`: repeated performance counter controls/results for `MC_CITF`, `MC_HUB`, `MC_RPB`, `MC_MCBVM`, `MC_MCDVM`, `MC_VM_L2`, `MC_ARB`, `ATC`, and `CHUB_ATC`. Common fields include `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, `CLEAR`, `COUNTER_LO`, `COUNTER_HI`, and result-control triggers.
- `ATC_*`: address translation cache controls, ATS/PRI/PASID disable bits, VM aperture ranges, ATC fault status, L1/L2 TLB/cache debug/status, VMID-to-PASID mapping for VMIDs 0-15, and outstanding ATS status.
- `GMCON_*`: GMC controller register-engine RAM access, stutter/self-refresh control, power-gating FSM access, performance monitor controls, busy masks, and debug/state fields.
- `VM_*`: VM L2 cache controls, context enable/fault handling, invalidate request/response bitmasks for domains 0-15, PRT apertures, context disable masks, page-table base/start/end address fields, protection fault status/address fields, MARC relocation windows, and SR-IOV VF framebuffer size/offset fields.
- `MC_SEQ_*`, `MC_PMG_*`, `MC_IMP_*`, `MC_IO_*`, `MC_BIST_*`: memory sequencer, power-management, impedance calibration, PHY I/O, training, framing/remapping, built-in self-test, and sequencer performance/status registers.

The file has no functions, types, includes, or runtime logic in this visible chunk. Its dependency direction is outward: AMDGPU C implementation files can include this header alongside address-definition headers and use the macros with register read/modify/write helpers. The constants encode hardware ABI: changing a mask or shift changes how the driver programs physical registers.

Integration role: this header is low-level register metadata for GMC 8.1. It lets higher-level memory-management, VM, power-management, diagnostics, and initialization code refer to named bitfields instead of hard-coded literals. Repeated VMID/domain/VF/channel definitions suggest use in loops or indexed setup paths elsewhere, but no such use is visible in the chunk.

Risks and maintenance notes:

- These constants are hardware-contract data; typos silently produce invalid register programming.
- Many fields are duplicated across numbered instances (`VMID0..15`, `VF0..15`, `D0/D1`, counters 0-3), so copy/paste or generator defects are plausible failure modes.
- Some names contain doubled `MASK`, such as `VM_FAULT_CLIENT_ID__MEMORY_CLIENT_MASK_MASK` and `MC_BIST_CMP_CNTL__CMP_MASK_BYTE_MASK`; this appears to distinguish a field named `*_MASK` from the macro suffix, but users must be careful when reading it.
- Several registers expose debug, parity-error injection, fault clearing, cache invalidation, power, and training controls. Incorrect writes could hang memory access, lose fault state, or destabilize display/GPU memory.
- The chunk begins with a truncated `#define` line and ends with a truncated `#defin`, so this excerpt alone is not syntactically complete.

Study notes: read macro names as `REGISTER__FIELD_MASK` plus `REGISTER__FIELD__SHIFT`. Full-width fields use `0xffffffff` and shift `0x0`; address-page fields commonly use `0xfffffff`, implying page-number rather than byte-address fields. VM invalidation and status fields are one bit per domain/VMID, while many timing/training registers pack several narrow timing values into one 32-bit register.

### Chunk 3: `chunk-26d8937e2617-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for the GMC 8.1 memory-controller block. It defines preprocessor constants only: each visible field is represented as `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`, intended for extracting or composing MMIO register values.

Important visible register families include memory sequencer power-management commands and timings (`MC_SEQ_PMG_CMD_*_LP`, `MC_SEQ_PMG_TIMING_LP`, `MC_SEQ_PMG_DVS_*`), training/test controls (`MC_SEQ_TCG_CNTL`, `MC_SEQ_TSM_*`, `MC_TSM_DEBUG_*`), PHY timing and broadcast controls (`MC_PHY_TIMING_*`, `MC_SEQ_PHYREG_BCAST`), memory PLL controls/status (`MPLL_*`, `MCLK_PWRMGT_CNTL`, `DLL_CNTL`), power-gating controls (`MC_SEQ_PMG_PG_*`), GDDR5 power-down sequencing (`MC_SEQ_G5PDX_*`), and extensive IO debug windows (`MC_IO_DEBUG_*`).

The `MC_IO_DEBUG_*` section dominates the chunk. It exposes repeated 8-bit lane/value fields (`VALUE0` through `VALUE3`) packed into 32-bit debug registers. The names encode lane/group and calibration domain: DQ byte lanes (`DQB0L`, `DQB0H`, etc.), DBI, EDC, WCK, CK, address/command lanes, D0/D1 channels, and calibration/debug modes such as `MISC`, `CLKSEL`, `OFSCAL`, `RXPHASE`, `TXPHASE`, `RX_VREF_CAL`, `CDR_PHSIZE`, `TXSLF`, `TXBST_PD`, `TXBST_PU`, `RX_EQ`, and WCDR equivalents.

There are no functions, structs, includes, or include guards visible in this chunk. Dependencies are implicit: these masks and shifts must be paired with register address definitions elsewhere and with AMDGPU/DRM register access helpers that read, mask, shift, and write MMIO values. Full-width fields like `*_DATA_MASK`, `*_CMD_MASK`, `*_RDATA_MASK`, and `*_COUNTER_MASK` use `0xffffffff` with shift `0x0`.

Integration role: this header is ABI/binary-tooling-relevant in the sense that it documents exact hardware bit layouts for GMC 8.1 registers. Driver code can use these macros to avoid hard-coded bit positions when programming memory timings, PLL state, power management, PHY debug/calibration, and sequencer/test machinery.

Risks and study notes: preserve the generated naming exactly, including awkward names like `*_MASK_MASK` for fields actually named `MASK`. High-bit constants such as `0x80000000` should be used through unsigned/u32 paths to avoid signed-int surprises. Manual edits are risky because D0/D1 and LP/non-LP variants are similar but not interchangeable. The chunk starts and ends mid-file, so the surrounding header context and final `MC_SEQ_DLL_STBY` definitions are incomplete here.

### Chunk 4: `chunk-26d8937e2617-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h`

Partial view of a C preprocessor header defining AMD GPU GMC 8.1 register field masks and shifts. This chunk is data-only: no functions, structs, includes, or executable logic are visible. Each register field appears as paired macros:

- `REGISTER__FIELD_MASK`
- `REGISTER__FIELD__SHIFT`

These are intended for bitfield extraction and construction when programming memory-controller-related hardware registers.

Important symbol groups visible:

- `MC_SEQ_DLL_STBY*`: DLL standby/low-power control fields such as enable, forced ADC/master standby values, entry/standby/exit delays, and CKE extension timing.
- `MC_DLB_*`: DLB setup, FIFO, status, PRBS test/checker configuration, write masks, sweep control, and miscellaneous status/configuration fields.
- `MC_ARB_HARSH_*`: read/write arbitration priority and bandwidth control fields, grouped by traffic group indices `GROUP0` through `GROUP7`.
- `MC_ARB_GRUB_PRIORITY*`: GRUB priority fields for GPU clients such as `CB`, `DB`, `TC`, `SDMA`, `SMU`, `VCE`, `UVD`, `HDP`, `MCIF`, `RLC`, `VMC`, `ISP`, and related read/write priority slots.
- `MCIF_WB_*`: MCIF writeback buffer manager control/status, buffer pitch, per-buffer status, address, offset, arbitration, urgency watermark, debug index/data, VCE control, and VMID control fields.

Dependencies are implicit: this header is meant to be consumed by C driver code that knows the corresponding register addresses and uses these masks/shifts with MMIO read/write helpers. The chunk itself does not expose those helpers or address definitions.

Integration role: this is ABI/binary-tooling-relevant hardware interface metadata. The exact numeric constants encode the layout of hardware registers, so downstream code can safely isolate or set fields without hardcoding bit positions inline.

Risks:

- Any incorrect mask or shift can silently program the wrong hardware bits.
- Some names are easy to misuse because of repeated patterns, especially read/write pairs and numbered buffers.
- Fields ending in `_MASK_MASK`, such as `MC_DLB_WRITE_MASK__BIT_MASK_MASK` and `MCIF_WB_HVVMID_CONTROL__MCIF_WB_ALLOWED_VMID_MASK_MASK`, are awkward but likely generated names; manual cleanup could break users expecting generated identifiers.
- This chunk starts mid-file and ends at the include guard close, so earlier definitions and context are unavailable.

Study notes: treat this file as generated register metadata. When reading driver code that uses it, look for helpers that combine `value << FIELD__SHIFT` with `FIELD_MASK`, and verify that register families match exactly, especially `RD` versus `WR`, buffer index `1`-`4`, and grouped arbitration fields.
