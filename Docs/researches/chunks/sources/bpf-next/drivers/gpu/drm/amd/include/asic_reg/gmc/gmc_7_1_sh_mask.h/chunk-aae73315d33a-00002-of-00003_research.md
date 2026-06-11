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
