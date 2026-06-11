# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h/chunk-aae73315d33a-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h/chunk-aae73315d33a-00002-of-00003_research.md` |
| 3 | 524288-751012 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h/chunk-aae73315d33a-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-aae73315d33a-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for the GMC 7.1 memory controller block. It defines only preprocessor constants: every visible symbol is a `*_MASK` / `*__SHIFT` pair describing bit positions inside 32-bit MMIO registers. There are no functions, structs, includes, or runtime logic in the visible portion.

Important symbol groups include memory-controller configuration (`MC_CONFIG`, `MC_CONFIG_MCD`, `MC_CG_CONFIG*`), arbitration and timing (`MC_ARB_*`, `MC_XBAR_*`), client interface controls (`MC_CITF_*`), hub read/write datapath controls (`MC_HUB_RDREQ_*`, `MC_HUB_WDP_*`, `MC_HUB_WRRET_*`), VM aperture/TLB fields (`MC_VM_*`), RPB/XPB routing and peer/P2P BAR fields (`MC_RPB_*`, `MC_XPB_*`), and performance counter setup/result fields (`*_PERFCOUNTER*`, `*_PERF_MON*`). The repeated naming pattern makes the register name appear before `__`, with the bitfield after it.

Its integration role is as a low-level register layout contract for AMD DRM driver code that programs or decodes GMC 7.1 hardware registers. Companion headers likely provide register addresses, while this file provides masks and shifts for read-modify-write operations and diagnostics. The include guard is `GMC_7_1_SH_MASK_H`.

Risks are mostly hardware ABI risks: incorrect mask/shift constants can silently program the wrong bits, break memory controller setup, corrupt performance-counter readings, or destabilize GPU memory/VM behavior. Many fields are duplicated across similarly named clients and channels, so copy/paste edits are error-prone. Several fields are reserved/debug/spare (`RSV`, `DEBUG_RSV`, `SPARE`, `FIELDNAME*`), which should not be casually modified without hardware documentation.

Study notes: treat this as source-of-truth register metadata, not business logic. When reading driver code that uses these symbols, look for patterns like `(value & FIELD_MASK) >> FIELD__SHIFT` or writes that combine shifted values with masks. Because this is chunk `00001-of-00003`, the file is incomplete here and ends mid-definition at `MC_MCBVM_PERFCOUNTER3_CFG__PERF_SEL_MASK`; do not assume the final symbol set or closing `#endif` from this chunk alone.

### Chunk 2: `chunk-aae73315d33a-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h`

Partial view of a generated-style AMD GPU register bitfield header for GMC 7.1. The chunk contains only `#define` constants, mostly `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` pairs used to extract or compose fields in 32-bit hardware registers. The chunk starts mid-definition and ends truncated, so include guards, comments, includes, and neighboring register address definitions are not visible.

Important symbol groups visible:

- Performance counters: `MC_MCDVM_PERFCOUNTER*_CFG`, `ATC_PERFCOUNTER*_CFG`, `MC_VM_L2_PERFCOUNTER*_CFG`, `CHUB_ATC_PERFCOUNTER*_CFG`, and `*_PERFCOUNTER_RSLT_CNTL` define fields for event selection, range end, mode, enable, clear, counter selection, start/stop triggers, global enable/clear, and stop-on-saturate behavior.
- ATC/ATS and VM translation: `ATC_VM_APERTURE*`, `ATC_ATS_CNTL`, `ATC_ATS_DEBUG`, `ATC_ATS_FAULT_*`, `ATC_L1*`, `ATC_L2*`, `ATC_VMID*_PASID_MAPPING`, and `ATC_VMID_PASID_MAPPING_UPDATE_STATUS` describe aperture ranges, ATS feature disables, fault reporting, L1/L2 translation cache controls, and VMID-to-PASID mappings.
- VM L2 and context controls: `VM_L2_CNTL*`, `VM_CONTEXT0/1_CNTL*`, `VM_INVALIDATE_REQUEST/RESPONSE`, `VM_PRT_*`, `VM_CONTEXTS_DISABLE`, page-table base/start/end address fields, and protection fault status/address/default address fields expose cache enable/invalidation, fault handling policy, VM context enablement, page-table physical/logical page numbers, and domain invalidation bits.
- GMCON power/stutter/register engine: `GMCON_RENG_*`, `GMCON_MISC*`, `GMCON_STCTRL_REGISTER_SAVE_*`, `GMCON_PERF_MON_*`, `GMCON_PGFSM_*`, `GMCON_MASK`, and `GMCON_DEBUG` cover register-engine execution, stutter/self-refresh control, deep sleep, critical register lock, PGFSM access, save ranges, and debug/status fields.
- Memory sequencer and DRAM programming: `MC_SEQ_CNTL*`, `MC_SEQ_DRAM*`, `MC_SEQ_RAS_TIMING*`, `MC_SEQ_CAS_TIMING*`, `MC_SEQ_MISC_TIMING*`, `MC_SEQ_PMG_*`, `MC_SEQ_RD_CTL*`, `MC_SEQ_WR_CTL*`, and `_LP` variants encode DRAM address mapping, timing parameters, power-management commands, read/write delay controls, and low-power timing alternatives.
- Training, BIST, and debug: `MC_SEQ_TRAIN_*`, `MC_TRAIN_*`, `MC_BIST_*`, `MC_SEQ_TCG_*`, `MC_SEQ_TSM_*`, `MC_TSM_DEBUG_*`, and `MC_SEQ_SUP_*` define wakeup/training events, EDC/PRBS status, built-in self-test command/data/compare registers, test command generation, training state machine controls, and sequencer supervisor/debug interfaces.
- Memory IO and PHY: `MC_IO_TXCNTL_*`, `MC_IO_RXCNTL*`, `MC_IO_*_STR_CNTL`, `MC_IO_CDRCNTL*`, `MC_SEQ_TXFRAMING_*`, `MC_SEQ_RXFRAMING_*`, `MC_IO_PAD_CNTL*`, `MC_PHY_TIMING*`, and `MC_IO_DEBUG_UP_*` cover per-channel/per-lane TX/RX bias, drive strength, termination, CDR, framing/remap, pad controls, PHY timing, and debug data.
- Clock/PLL controls: `MCLK_PWRMGT_CNTL`, `DLL_CNTL`, `MPLL_*` fields describe memory clock DLL readiness/reset/bypass, MPLL microcode instructions, function controls, spread-spectrum values, power/reset controls, and per-block PLL status.

Dependencies and integration role: this header has no visible runtime logic and no visible include dependencies in the chunk. It is intended to be consumed by AMD DRM/GPU driver code that reads/writes MMIO registers, likely alongside a companion header containing register offsets. The naming convention allows common register helpers to mask and shift values without hard-coding bit positions at call sites.

Risks and gotchas:

- These constants are hardware ABI: changing a mask or shift changes MMIO programming semantics and can break memory management, power management, training, or diagnostics.
- Many register families repeat for channels, contexts, VMIDs, counters, and low-power variants; copy/paste mistakes are easy to miss.
- Names like `*_MASK_MASK` are intentional-looking generated names where the field itself is named `MASK`; tooling should not blindly collapse them.
- Some fields touch debug, test, PLL, training, BIST, power-gating, and fault-control behavior. Driver writes using these macros need careful read-modify-write discipline and hardware sequencing.
- This chunk alone does not show which fields are safe to program, reset values, register offsets, or sequencing requirements. Study it with the matching register-address header and call sites that use these masks.

### Chunk 3: `chunk-aae73315d33a-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GMC 7.1 memory-controller hardware. It contains only C preprocessor constants, pairing each register field with a `*_MASK` and `*__SHIFT` value for extracting or composing fields in 32-bit MMIO register values.

Important symbols are grouped by hardware register families:

- `MC_IO_DEBUG_UP_37` through `MC_IO_DEBUG_UP_159`: repeated four-byte `VALUE0`..`VALUE3` fields with masks `0xff`, `0xff00`, `0xff0000`, `0xff000000` and shifts `0`, `8`, `16`, `24`.
- `MC_IO_DEBUG_*`: extensive PHY/debug fields for DQ/DQB, DBI, EDC, WCK, CK, address, command, WCDR, RX/TX phase, RX equalization, VREF calibration, offset calibration, clock select, self-test, and pull-up/pull-down boost settings. Most expose the same four 8-bit subfields.
- `MC_SEQ_*`: memory sequencer controls, including pipe delays, clock gating, GDDR5 power-down commands, special-register read/status, PHY broadcast masks, DVS commands, and DLL standby timing.
- `MC_DLB_*`: data-loopback or diagnostic loopback controls/status, including PRBS configuration, FIFO setup, sweep controls, write masks, and status registers.
- `MC_ARB_HARSH_*`: memory arbitration priority and throttling controls for read/write paths, grouped into high/low, bandwidth period/count/saturation, and control registers.

There are no functions, types, includes, or runtime dependencies visible here. Integration is via textual inclusion by AMDGPU register-access code that needs stable symbolic constants for bit manipulation. The naming convention encodes register and field names directly, so call sites can combine masks/shifts with register read/write helpers from elsewhere.

Risks are mostly ABI/hardware-contract risks rather than C logic risks. Any incorrect mask or shift would silently program the wrong hardware bitfield. Repeated patterns reduce conceptual complexity but increase copy/generated-data risk. Several field names include doubled `MASK_MASK` forms, such as `MC_SEQ_PHYREG_BCAST__CKE_MASK_MASK`, which appear intentional from field names containing `MASK`; consumers must use the exact macro names. The leading `fine MC_IO_DEBUG_UP_37__VALUE3_MASK` is visibly truncated in the provided chunk and should be treated as a chunk-boundary artifact, not enough evidence of a source typo.

Study notes: read this as a hardware register map, not hand-written driver logic. The common pattern is `FIELD_MASK` plus `FIELD__SHIFT`; extraction would generally be `(reg & MASK) >> SHIFT`, while insertion would shift a value and mask it. The later `MC_SEQ`, `MC_DLB`, and `MC_ARB_HARSH` sections are more semantically meaningful than the long `MC_IO_DEBUG_*` blocks because they expose control/status behavior rather than uniform debug byte lanes.
