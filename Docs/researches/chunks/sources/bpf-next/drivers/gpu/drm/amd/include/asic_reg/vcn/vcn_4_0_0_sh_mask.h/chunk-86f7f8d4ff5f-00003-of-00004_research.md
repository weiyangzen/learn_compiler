## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h`

Partial generated-style AMD VCN 4.0.0 register bitfield header. This chunk defines `*_SHIFT` and `*_MASK` constants for hardware register fields, not executable logic. It is ABI/binary-tooling relevant because these constants encode MMIO register layouts used to program and inspect the VCN/UVD video, JPEG, memory-interface, power, virtualization, and scheduler blocks.

Important visible groups include:

- LMI/UVD memory interface controls: `UVD_LMI_CTRL`, `UVD_LMI_CTRL2`, `UVD_LMI_STATUS`, urgent controls, coherency bits, cache VMIDs, BAR high/low address fields, swap controls, MC credit fields, perf counters.
- JPEG decode/register block: `UVD_JPEG_CNTL`, ring-buffer base/read/write pointers, decode counters, SPS/image dimensions, interrupt enable/status bits, tier controls, output buffer controls, tiling/address config for GFX8/GFX10, soft reset.
- JPEG ring-buffer controller: `UVD_JRBC_*` fields for RB/IB pointers, sizes, status, condition-read timers, illegal-command and timeout status, preemption fence command/data.
- JMI/JPEG memory interface: urgent/QoS controls, page-fault controls, burst/swap/drop/clamping, per-client VMIDs, many 64-bit BAR low/high address registers, clean status, latency/perf counters, atomic controls, RAS controls.
- JPEG common and clock-gating: system interrupt enable/status/ack, memcheck interrupt enable/status/ack, master interrupt control, IH metadata fields, arbitration drops, `JPEG_CGC_*`, memory light/deep/shutdown controls, perf-bank counters.
- Power/feature/runtime state: `UVD_PGFSM_CONFIG`, `UVD_PGFSM_STATUS`, `UVD_POWER_STATUS`, `UVD_JPEG_POWER_STATUS`, DPG LMA controls, scratch registers, page-fault status/clear bits, clock down-spread controls, timestamp counters, `VCN_FEATURES`, RAS poison status, version fields, doorbell controls, RB enable/write-pointer controls.
- MMSCH scheduler/virtualization: microcode/SRAM address/data, VF context/GPCOM address and mailbox fields, interrupts, timeout/idle bits, non-cache windows, GPU IOV command/status/context blocks, VFID FIFO pointers, VM busy status.
- The chunk ends mid-definition in `uvd0_slmi_adpdec`, so that address block is incomplete here.

Dependencies are only C preprocessor consumers. The naming convention is consistent: register name, field name, then `__SHIFT` or `__MASK`; field extraction/set code is expected to combine these constants with register read/write helpers elsewhere. The constants use `L`-suffixed 32-bit masks, so consumers should avoid signed-width surprises when shifting or comparing high-bit masks such as `0x80000000L`.

Risks and notable quirks visible in this chunk:

- This is likely generated hardware-description material; manual edits are high risk because a single mask/shift mismatch can silently misprogram hardware.
- `UVD_PGFSM_STATUS` block appears to contain `#define UVD_PGFSM_CONFIG__UVDNB_PWR_CONFIG_MASK 0x30000000L` inside the status section, which looks like a naming/placement anomaly visible in the source.
- Several MMSCH GPU IOV fields use `FUNCTINO_ID` / `NEXT_FUNCTINO_ID`, likely preserving a hardware/spec spelling typo; downstream code must use the exact symbol names.
- Many paired 64-bit BAR registers split low/high 32-bit halves. Programming order, alignment, and VMID selection matter, but exact sequencing is not visible in this chunk.
- Interrupt/status/ack registers often share identical bit layouts; confusing enable/status/ack masks would produce missed or stuck interrupts.
- Ring-buffer pointer masks generally start at shift `0x4`, implying 16-byte granularity. Raw pointer values must be aligned before masking.
- Memcheck clamping/drop controls and page-fault clear/status fields are security/stability sensitive because they govern out-of-range memory behavior.

Study notes: read this as a register map, not a normal API. Group symbols by address block comments first, then by data path: command rings, JPEG decode/encode, memory interface, power gating, virtualization, interrupts/RAS. For any driver change, verify the paired register address header and the call site using these masks; this file alone gives field layout but not reset values, legal enum values, or required programming sequences.
