# Chunk Research: chunk_8b31ab074293_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`
Line range: 4739-7122

## Scope

This chunk is a generated-style AMD VCN 4.0.3 register field header segment. It contains only preprocessor constants: 2,171 `#define` entries plus register/address-block comments. There are no functions, types, or executable statements in the range.

The chunk starts in the middle of `UVD_LMI_VCPU_CACHE_VMIDS_MULTI` mask definitions, then covers LMI control/status/performance fields, VCN RAS control, JPEG decoder registers, JPEG SCLK/output/tiling registers, EDCC error-status banks, JRBC command ring fields, JMI/LMI JPEG memory-interface controls, common JPEG/JMI interrupt and memory-check registers, JPEG clock/memory clock-gating registers, JPEG perf-bank counters, and the beginning of UVD power-gating FSM fields. It ends inside `UVD_PGFSM_STATUS`, after status shifts and before the remaining status masks.

Visible address blocks include:

- Existing LMI block continuing from the previous chunk.
- `aid_uvd0_uvd_jpeg0_jpegnpdec`.
- `aid_uvd0_uvd_jpeg_sclk0_jpegnpsclkdec`.
- `aid_uvd0_vcn_edcc_dec`.
- `aid_uvd0_uvd_jrbc0_uvd_jrbc_dec`.
- `aid_uvd0_uvd_jmi0_uvd_jmi_dec`.
- `aid_uvd0_uvd_jmi_common_dec`.
- `aid_uvd0_uvd_jpeg_common_dec`.
- `aid_uvd0_uvd_jpeg_common_sclk_dec`.
- `aid_uvd0_uvd_pg_dec`.

## APIs And Data Surface

The "API" provided by this chunk is the macro namespace consumed by AMDGPU/VCN driver code when composing or decoding memory-mapped register values. Every register field generally has a `__SHIFT` macro and a corresponding `_MASK` macro, using names of the form:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

Important groups exported in this line range include:

- LMI/MC interface fields: `UVD_LMI_VCPU_NC_VMIDS_MULTI`, `UVD_LMI_LAT_CTRL`, `UVD_LMI_LAT_CNTR`, `UVD_LMI_AVG_LAT_CNTR`, `UVD_LMI_SPH`, `UVD_LMI_CTRL2`, `UVD_LMI_URGENT_CTRL`, `UVD_LMI_CTRL`, `UVD_LMI_STATUS`, `UVD_LMI_PERFMON_*`, `UVD_LMI_ADP_SWAP_CNTL`, VMID selectors, MC credits, ADP indirect index/data, ADP page-fault enable, prefetch control, and MIF reference-luma 64-bit BAR fields.
- RAS and JPEG non-power-domain decode fields: `VCN_RAS_CNTL`, `UVD_JPEG_CNTL`, JPEG ring-buffer base/write/read/size, decode count, SPS picture format fields, restart timer, scratch, local JPEG interrupt enable/status fields, tier-control fields, and tier status.
- JPEG SCLK/output fields: `UVD_JPEG_OUTBUF_CNTL`, output write/read pointers, pitch/UV pitch, GFX8/GFX10 tiling surfaces/address config, address mode, output XY, GPCOM command/data registers, scratch, and soft reset.
- EDCC status fields: `VCN_UE_ERR_STATUS_*` for VIDD, VIDV, JPEG0S/JPEG0D through JPEG7S/JPEG7D, and `VCN_CE_ERR_STATUS_*_MMSCHD`.
- JPEG ring-buffer controller fields: `UVD_JRBC0_UVD_JRBC_*` for ring/IB write pointers, control, urgent control, reference data, conditional read timers, soft reset, status, buffer status, preempt command/fence data, ring size, and scratch.
- JPEG memory-interface fields: `UVD_JMI0_UVD_JPEG_DEC_PF_CTRL`, `UVD_JMI0_UVD_LMI_JRBC_CTRL`, `UVD_JMI0_UVD_LMI_JPEG_CTRL`, `UVD_JMI0_JPEG_LMI_DROP`, JRBC/JPEG VMID selectors, preempt fence BARs, JRBC ring/IB BARs, JPEG read/write BARs, swap controls, atomic controls, and atomic user write BARs.
- Common JMI fields: `UVD_JADP_MCIF_URGENT_CTRL`, `UVD_JMI_URGENT_CTRL`, `UVD_JMI_CTRL`, memory-check safe address/clamping, JMI latency/perfmon counters, clean-status bits for LMI and JPEG cores, and `UVD_JMI_CNTL`.
- Common JPEG system interrupt fields: `JPEG_SOFT_RESET_STATUS`, `JPEG_SYS_INT_EN`, `JPEG_SYS_INT_EN1`, `JPEG_SYS_INT_STATUS`, `JPEG_SYS_INT_STATUS1`, `JPEG_SYS_INT_ACK`, and `JPEG_SYS_INT_ACK1`.
- JPEG memory-check interrupt fields: `JPEG_MEMCHECK_SYS_INT_EN`, `JPEG_MEMCHECK_SYS_INT_EN1`, `JPEG_MEMCHECK_SYS_INT_STAT`, `JPEG_MEMCHECK_SYS_INT_STAT1`, `JPEG_MEMCHECK_SYS_INT_STAT2`, `JPEG_MEMCHECK_SYS_INT_ACK`, `JPEG_MEMCHECK_SYS_INT_ACK1`, and `JPEG_MEMCHECK_SYS_INT_ACK2`.
- JPEG common control fields: `JPEG_MASTINT_EN`, `JPEG_IH_CTRL`, `JRBBM_ARB_CTRL`.
- JPEG clock/memory clock gating fields: `JPEG_CGC_GATE`, `JPEG_CGC_CTRL`, `JPEG_CGC_STATUS`, `JPEG_COMN_CGC_MEM_CTRL`, `JPEG_DEC_CGC_MEM_CTRL`, and `JPEG_ENC_CGC_MEM_CTRL`.
- JPEG performance-bank fields: `JPEG_PERF_BANK_CONF`, `JPEG_PERF_BANK_EVENT_SEL`, and `JPEG_PERF_BANK_COUNT0` through `JPEG_PERF_BANK_COUNT3`.
- Power-gating FSM fields: full `UVD_PGFSM_CONFIG` shift/mask definitions and the start of `UVD_PGFSM_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. The only behavior is compile-time macro substitution by C preprocessing.

Driver code using these definitions typically follows register programming flows outside this file:

- Read-modify-write flows combine a field value with a `__SHIFT` and `_MASK`, then write the resulting register value to a VCN MMIO register whose address is defined in a companion register-offset header.
- Poll/status flows read a register and isolate fields with `_MASK` and `__SHIFT`.
- Interrupt flows use enable, status, and ack registers with matching bit layouts. This chunk shows this pattern for local JPEG interrupts, common JPEG system interrupts, and JPEG memory-check interrupts.
- Reset and power flows use paired control/status fields. Examples include JPEG soft reset controls/status, JRBC soft reset/status, JMI clean-status bits, clock-gating active/status bits, and `UVD_PGFSM_CONFIG` versus `UVD_PGFSM_STATUS`.
- Error handling flows use EDCC `*_ERR_STATUS_LO_*` and `*_ERR_STATUS_HI_*` pairs: low registers expose valid flags, address, and memory id; high registers expose ECC/parity/other classification, error info, counters, poison or FED fields, reserved bits, and `Err_clr`.

Because these are raw macros, ordering in the file matters only for humans and generated include consistency, not for execution.

## State And Invariants

The state modeled by this chunk is hardware register state, not C variable state. Important hardware state categories include:

- VMID state for LMI VCPU cache/non-cache accesses, RBC ring/IB accesses, JRBC ring/IB accesses, JPEG read/write accesses, atomic writes, and preempt fence writes.
- Memory-interface state for read/write burst limits, arbitration waits, urgency/QoS watermarks, MC/UMC urgent assertion, outstanding read behavior, write-clean timers, coherency enables, page-fault handling, prefetch controls, BAR low/high address halves, and byte/MC swap controls.
- JPEG decode state for request enable, error reset, debug mux, format conversion, VUP mode, timeout handling, ROI crop behavior, ring-buffer pointers, output-buffer pointers, pitch, tiling/address modes, GPCOM command/data, picture dimensions, chroma/output format, sampling factors, tables, restart interval, and decode counters.
- Interrupt state for local JPEG events/errors, common system interrupt enables/status/ack, memory-check interrupt enables/status/ack, master interrupt enable, interrupt handler routing/control, and RAS control readiness/rearm.
- EDCC/RAS state for uncorrectable and correctable error reporting across VIDD, VIDV, MMSCHD, and per-JPEG SRAM/data banks.
- Clean/reset/power/clock state for LMI/JMI clean signals, JPEG/JRBC/JMCIF soft reset status, JPEG decode/encode/common clock-gating gates/status, memory low-power controls, and PGFSM power config/status per UVD sub-block.

Key invariants visible from field layout:

- Most registers are 32-bit fields, reflected by masks ending in `L` and many full-register masks of `0xFFFFFFFFL`.
- VMID fields are usually 4-bit nibbles; multiple VMIDs are packed at 4-bit boundaries.
- 64-bit addresses are split into low `BITS_31_0` and high `BITS_63_32` registers, both full-width masks.
- Common interrupt enable/status/ack groups intentionally mirror each other. Code that changes one set must preserve bit-position symmetry across `*_EN`, `*_STATUS` or `*_STAT`, and `*_ACK` registers.
- Decode-core fields are repeatedly indexed for JPEG0 through JPEG7. The bit placement is mostly linear and packed, so off-by-one copy/paste errors are a high risk when regenerating or editing manually.
- EDCC status low/high pairs repeat a common schema. Low status masks cover valid flags, address, and memory id. High status masks cover error type/details/counters and clear bits. Correctable MMSCHD status uses `CE_Cnt`, `Other`, and `Poison`, while uncorrectable banks use `UE_Cnt`, `Parity`, and `FED_Cnt`.
- Clock-gating status bits pair VCLK/SCLK active status per JPEG decoder instance and for JPEG encode/JMCIF/JRBBM domains.
- `UVD_PGFSM_CONFIG` uses 2-bit fields for each UVD sub-block power config from bit 0 through bit 29; `UVD_PGFSM_STATUS` begins with the same 2-bit packing pattern.

## Dependencies

This header depends on companion AMD ASIC register headers that provide the actual register offsets and any higher-level helper macros. By itself, this chunk only names field positions and masks. The likely neighboring dependencies are:

- The same `vcn_4_0_3_sh_mask.h` chunks before and after this range for complete register definitions split by oversized-file chunking.
- Companion VCN 4.0.3 offset headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/`, commonly used together with `*_sh_mask.h` headers.
- AMDGPU register access helpers outside this file, such as code that performs `RREG32`, `WREG32`, `SOC15_REG_OFFSET`, or generated register-index lookups.
- VCN/JPEG driver code that uses these macros to initialize rings, program JPEG decode/output surfaces, handle interrupts, set up VMIDs/BARs, manage reset/clock/power gates, and read/clear RAS or memory-check status.
- Hardware register specification generation tooling. The consistent names, fixed-width masks, and address-block comments indicate that this file is generated or maintained from AMD register databases rather than hand-authored driver logic.

No local includes, C declarations, or helper definitions appear in this chunk.

## Risks

The primary risk is semantic drift between these constants and the hardware specification. Since consumers treat these macros as authoritative field encodings, a wrong shift or mask can silently program the wrong hardware bits.

Boundary risk exists at both ends of the requested range. The first lines are only the tail of `UVD_LMI_VCPU_CACHE_VMIDS_MULTI`, and the final lines are only the first part of `UVD_PGFSM_STATUS`. Any per-register analysis or automated completeness check must merge with adjacent chunks before declaring those two registers complete.

Interrupt register symmetry is fragile. `JPEG_SYS_INT_EN`, `JPEG_SYS_INT_STATUS`, and `JPEG_SYS_INT_ACK` share many bit positions, as do memory-check `EN`, `STAT`, and `ACK` registers. If a later change updates one group without matching the others, interrupt masking or clearing could break.

Indexed JPEG0-JPEG7 fields create copy/paste and generation risks. This chunk has repeated decode-core, JRBC, output-buffer, memcheck, EDCC, clock-gating, and reset fields for eight JPEG decoder lanes; one shifted index or skipped bit would affect only one lane and may be hard to detect without hardware tests.

Full-register and split-address fields can be misused by consumers. BAR low/high pairs need coherent 64-bit programming order and correct VMID/swap settings; using only one half or mixing endian/swap fields can direct hardware DMA to the wrong address.

EDCC clear bits are high-impact. `Err_clr` fields share the high bit in many high-status registers; code that writes an entire decoded status value back instead of an explicit clear mask can accidentally clear or preserve stale error state incorrectly.

Reserved masks are exposed for several EDCC high registers. Driver code should avoid writing reserved bits unless the hardware programming guide explicitly requires a preserved read-modify-write pattern.

Power/clock/reset fields affect block availability. Incorrect `JPEG_CGC_*`, `JPEG_*_CGC_MEM_CTRL`, `JPEG_SOFT_RESET_STATUS`, `UVD_JMI_CNTL`, or `UVD_PGFSM_*` usage can leave JPEG, JRBC, JMCIF, or UVD sub-blocks gated or reset while software expects them to service rings and interrupts.

## Unresolved Cross-Chunk References

- Lines before 4739 contain the `UVD_LMI_VCPU_CACHE_VMIDS_MULTI` comment and the missing shift definitions for earlier VCPU cache VMID fields. This chunk starts with only the tail masks for that register.
- The previous chunk likely contains earlier LMI register families and the address-block context for the initial LMI section.
- Lines after 7122 contain the rest of `UVD_PGFSM_STATUS` masks and any following power-gating or later VCN register definitions. This chunk cannot fully document `UVD_PGFSM_STATUS` alone.
- Actual register offsets are not present in this `*_sh_mask.h` file. Consumers must pair these field macros with companion offset headers to know MMIO addresses.
- Higher-level driver flows that consume these macros are outside this chunk, so exact call sites for JPEG ring setup, interrupt handling, RAS processing, clock gating, and power gating remain cross-file references.
