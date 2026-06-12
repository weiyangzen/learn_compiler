# Chunk Research: chunk_3e3f863074fd_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h`
Line range: 5157-9960

## Scope

This chunk is a generated-style AMDGPU GMC 8.1 register bitfield header segment. It contains only preprocessor constants: 4804 `#define` lines covering 499 visible register-like macro groups. Each register field is exposed as a pair of macros named `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.

The chunk begins in the middle of the `MC_XPB_CLG_CFG29` field set, continues through memory-crossbar, performance counter, ATC/VM, GMCON, and memory-sequencer/PHY-control masks, and ends in the middle of `MC_SEQ_WR_CTL_2_LP`. There is no include guard, function, type, or variable declaration visible in this range.

## APIs And Data Defined

The API surface is a flat C preprocessor namespace for extracting and composing bitfields in 32-bit hardware register values. Consumers pair these `_MASK` and `__SHIFT` macros with register offset macros from the paired GMC 8.1 offset header and the AMDGPU register-access helpers.

Major visible groups:

- `MC_XPB_*` fields at lines 5157-5244 cover XPB client-group configuration slots 29-36, read comparators/masks, write-combine buffer selection, load-balancer type, peer-to-peer BAR selection, and host/side flush selectors.
- `MC_XBAR_*` fields at lines 5245-5402 cover memory crossbar address decoding, remote request enables, read/write request and return credits, channel remap, arbitration priority/burst controls, FIFO monitor controls/results, and spare words.
- `*_PERFCOUNTER_*` fields at lines 5403-5884 cover low/high counter words, compare values, counter configuration, and result control for MC CITF, HUB, RPB, MCBVM, MCDVM, VM L2, MC_ARB, ATC, and CHUB_ATC blocks. Common config fields include `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR`; common result-control fields include counter select, start/stop triggers, `ENABLE_ANY`, `CLEAR_ALL`, and stop-on-saturate.
- `ATC_*` fields at lines 5885-6338 cover ATS/ATC aperture configuration, ATS control/debug/status/fault reporting, ATC clock gating, L2 and L1 TLB/cache debug/status, VMID-to-PASID mapping for VMIDs 0-15, VMID outstanding status, SMU status, and L2 status extensions.
- `GMCON_*` fields at lines 6339-6510 cover RENG RAM indexing/data, RENG execute controls, stutter/deep-sleep/power-management controls, register-save ranges and exclusions, GMCON performance monitor control/results, PGFSM command read/write controls, busy/handshake masks, low-power target, and debug status.
- `VM_*` and `MC_VM_*` fields at lines 6511-7222 cover VM L2 cache configuration/invalidation/status, VM context 0/1 control and fault behavior, dummy-page faults, context page-table base/start/end fields, invalidate request/response bits for domains 0-15, PRT apertures, context disable bits, fault status/client/address/default address fields, VM bank selection, identity apertures, VF framebuffer size/offset registers, northbridge/MMIO and MARC mapping fields, and MB L1 TLS0 control/range/fault status.
- `MC_SEQ_*`, `MC_PMG_*`, `MC_IMP_*`, `MC_TRAIN_*`, and `MC_IO_*` fields at lines 7223-9634 cover the memory sequencer control/timing surface: DRAM mode controls, RAS/CAS/misc timing, power-management commands/configuration, impedance calibration, WCDR controls, training wakeup/capture/mask/clear registers, EDC thresholds/status, IO TX/RX controls for DPHY/APHY D0/D1 lanes, drive-strength controls, CDR controls, FIFO controls, TX/RX framing maps, pad controls, BIST control/data/result fields, sequencer perf counters/status, reserved fields, supervisor controls, and register/bit remap fields.
- Low-power timing mirror groups at lines 9819-9960 define `_LP` variants for RAS/CAS/misc timing, read controls, write controls, and the beginning of `MC_SEQ_WR_CTL_2_LP`.

## Control Flow

There is no executable control flow in this chunk. There are no functions, branches, loops, inline helpers, or preprocessor conditionals visible here.

Runtime control flow is indirect. Driver code reads or writes a GMC register, then uses these macros to isolate or assemble the relevant fields. A typical read path masks a register value and shifts it down; a typical write path shifts a field value up, masks it, and ORs it with other fields. The order-sensitive hardware flows are represented only as named fields:

- VM and ATC invalidation flow is represented by request/status fields such as `VM_L2_CNTL2__INVALIDATE_ALL_L1_TLBS`, `VM_L2_CNTL2__INVALIDATE_L2_CACHE`, `VM_INVALIDATE_REQUEST__INVALIDATE_DOMAIN_*`, `VM_INVALIDATE_RESPONSE__DOMAIN_INVALIDATED_*`, and `ATC_ATS_VMID_STATUS__VMID*_OUTSTANDING`.
- Fault handling flow is represented by context/fault fields such as VM protection fault enable/save/default bits, fault status fields, `ATC_ATS_FAULT_*`, and `MC_VM_MB_L1_TLS0_PROTECTION_FAULT_*`.
- Memory power/stutter/training flows are represented by fields in `GMCON_MISC*`, `GMCON_PGFSM_*`, `MC_PMG_*`, `MC_SEQ_TRAIN_*`, and `MC_IO_*`, but sequencing rules are outside this header.

## State And Data Effects

The chunk declares no storage and mutates no state by itself. The constants are hardware ABI data used to interpret or produce MMIO register values.

State affected by consumers includes:

- XPB/XBAR routing and credit state through peer-to-peer BAR, flush, remote request, channel remap, arbitration, and credit fields.
- Performance counter state through enable, clear, select, trigger, compare, and saturation fields across multiple GMC/ATC blocks.
- ATC and VM translation state through aperture, PASID mapping, TLB/cache invalidation, context enable/depth/block-size, page-table address, bank-select, PRT, identity aperture, and fault-default fields.
- Fault reporting state through protection-fault address/status/client fields, ATC ATS fault info/address/status fields, and MB L1 TLS0 fault fields.
- Power and memory-controller state through GMCON stutter/deep-sleep/PGFSM fields, PMG configuration, DRAM timing, impedance calibration, training wakeups, IO PHY TX/RX/CDR controls, pad controls, BIST fields, and sequencer supervisor/status fields.

Most masks fit within a 32-bit register word; full-width fields use `0xffffffff` masks. Repeated numbered fields use regular bit positions, such as VMID/domain status bits and byte/bit remap fields.

## Dependencies

- This header depends on the paired register-offset definitions for GMC 8.1, likely `gmc_8_1_offset.h`, to identify which register address a field belongs to. This chunk provides field positions only.
- Consumers depend on AMDGPU register helpers and bitfield conventions, such as read/write MMIO helpers plus idioms equivalent to `(value & FIELD_MASK) >> FIELD__SHIFT` and `(field << FIELD__SHIFT) & FIELD_MASK`.
- Macro naming must stay aligned with generated AMD ASIC register data and with other ASIC headers. Cross-ASIC code often relies on stable field names while including the header for the active GPU family.
- The semantic meaning, reset values, access permissions, write-one-to-clear behavior, and required hardware sequencing are not encoded here; those depend on hardware documentation and the driver code using these macros.

## Risks And Invariants

- The file is a global macro namespace. Renaming or duplicating a macro can break all consumers at compile time, while a wrong mask or shift can compile cleanly and silently access the wrong bits.
- The `_MASK` and `__SHIFT` pair for each field is an invariant. Consumers assume the mask and shift describe the same bit slice; mismatches would corrupt register programming.
- Generated repetition is intentional. Arrays such as VMID mappings, invalidation domains, training wakeup bits, TX/RX framing bytes, IO D0/D1 lane controls, BIST data words, and bit remap registers should not be manually deduplicated in this header.
- Several fields control high-risk hardware behavior: VM invalidation, page-table addressing, protection fault handling, stutter/deep-sleep, PGFSM power commands, memory timing, PHY training, and BIST. Wrong values can cause GPU hangs, stale translations, memory training failures, or unreliable fault reporting.
- Reserved fields are still exposed, for example `GMCON_MISC2_RESERVED*`, `PMVCAL_RESERVED`, and sequencer reserve fields. Driver code should avoid changing reserved bits unless the hardware programming guide requires it.
- Chunk boundaries split semantic register groups. The first visible group lacks the earlier `MC_XPB_CLG_CFG29` fields, and the final `MC_SEQ_WR_CTL_2_LP` register continues after line 9960.

## Unresolved Cross-Chunk References

- Lines before 5157 contain the beginning of the file and earlier GMC mask groups, including the start of `MC_XPB_CLG_CFG29` and likely the include guard/license context.
- Lines after 9960 continue `MC_SEQ_WR_CTL_2_LP` and the rest of the generated mask header, including the closing include guard.
- The paired offset header is needed to map each register field group to a hardware address.
- Runtime behavior and legal sequencing for VM invalidation, PASID updates, stutter/PGFSM operations, training wakeups, BIST, and PHY controls are determined by AMDGPU call sites and hardware documentation outside this chunk.
- Cross-ASIC compatibility cannot be resolved from this chunk alone; similarly named fields in adjacent GMC versions may differ in masks, shifts, or register availability.
