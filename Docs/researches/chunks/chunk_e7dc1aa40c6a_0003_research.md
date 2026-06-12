# Chunk Research: chunk_e7dc1aa40c6a_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h`
Line range: 4741-7308

## Scope

This chunk is a middle slice of the generated VCN 4.0.5 register shift/mask header. It contains C preprocessor macros only: no structs, functions, enums, inline helpers, or executable statements.

The range starts inside the `uvd_lmi_adpdec` address block with LMI adapter swap, VMID, credit, prefetch, and reference-bar fields. It then covers complete or mostly complete register-field groups for JPEG decode, JPEG ring-buffer command handling, JPEG memory interface, common JPEG interrupts and clock gating, UVD power-gating/state registers, unified scheduler registers, and the beginning of the VCN MES/cprs64 block. The chunk ends at `VCN_MES_LOCAL_SCRATCH_APERTURE`; the next local scratch base fields and later cprs64/MES fields are outside this range.

The visible slice has 2,568 lines, 2,136 `#define` lines, 1,068 `__SHIFT` macros, and 1,092 `_MASK` macros. The count mismatch is expected in generated hardware headers because some comments/address-block markers are present and the requested range starts and ends mid-file.

## APIs And Data Defined

The exported API is a large set of field constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers use these constants with the matching VCN 4.0.5 offset header and AMD register update helpers to pack, extract, or test fields in MMIO register values.

Major visible groups are:

- LMI adapter and memory-interface fields: `UVD_LMI_ADP_SWAP_CNTL`, `UVD_LMI_RBC_RB_VMID`, `UVD_LMI_RBC_IB_VMID`, `UVD_LMI_MC_CREDITS`, indirect index/data, prefetch control, and reference luma 64-bit BAR low/high fields.
- JPEG decode front-end fields in `uvd_jpegnpdec`: request/error reset enable, ring-buffer base/read/write/size fields, picture size and chroma/output format fields, restart/error timer, interrupt enable/status bits, tier/component sampling and quantization fields, output-buffer control/pointers, pitch, GFX8/GFX10 tiling/address-mode fields, GP command/data, index/data, and scratch fields.
- JPEG RBC fields in `uvd_uvd_jrbc_dec`: ring-buffer write/read pointers, control, IB size/update, urgent control, reference data, conditional-read timers, soft reset, status, ring/IB buffer status, preempt command and fence data, ring size, and scratch.
- JPEG memory-interface fields in `uvd_uvd_jmi_dec`: urgent controls, encoder prefetch, JMI/LMI/JRBC/JPEG/EJPEG/scaler control, drop controls, memcheck clamping and safe addresses, VMIDs, latency counters, perfmon control/counts, clean-status flags, many 64-bit BAR low/high pairs for JPEG/JRBC/EJRBC/PEL/bitstream/scaler/fence paths, swap controls, atomic controls and atomic write bars, RAS controls, and JPEG2 decode prefetch.
- Common JPEG system fields in `uvd_uvd_jpeg_common_dec`: soft-reset status, system interrupt enable/status/ack bits, memcheck interrupt enable/status/ack bits, IOV active function id, master interrupt enable, IH control, and JRBBM arbitration.
- JPEG common SCLK fields in `uvd_uvd_jpeg_common_sclk_dec`: clock-gating gate/control/status, common/decoder/JPEG2/encoder CGC memory controls, second soft reset, and performance-bank configuration/event/count fields.
- UVD power-gating and shared VCN state in `uvd_uvd_pg_dec`: PGFSM config/status, power status, JPEG power status, MC space accounting, PG indirect index/data, harvesting, DPG LMA control/data/mask/pause, scratch registers, free counter, DPG VCPU cache bar/offset/VMID, register filter enable, PF status, VCPU error-detection ranges and fault metadata, MMSCH and atomic spaces, GFX8/GFX10 address config, general counters, clock deep-sleep controls, timestamp counter, feature flags, GPUIOV status, DLDO config/status, version, UMSCH controls, doorbell controls, AGDB controls/masks, ring-buffer enable/write-pointer controls, ring read/write pointers, and DPG LMA control 2.
- UMSCH/MES scheduler fields in `uvd_vcn_umsch_dec`: MES control, scheduler control, AGDB write pointers, mailboxes and responses, spare registers, UTCL1 control, MES busy status, ring base/size/pointers, master interrupt/IH/system interrupt enable/status/ack/source fields, IH context control, force controls, and MES reset control.
- Beginning of `uvd_vcn_cprs64dec`: MES program counter and interrupt-vector starts, `VCN_MES_CNTL`, pipe priority controls, priority registers for pipes 0-3, header dump, machine interrupt enable/interrupt/scratch/instruction pointer fields, RISC-V-like machine CSR low/high fields, cache operation controls, counters/timers/identity registers, data-cache base/op controls, compare timer fields, GP registers, data-memory indirect address/data, and local aperture/base/mask fields up to local scratch aperture.

## Control Flow

There is no direct runtime control flow in this chunk. It is generated compile-time data.

The usual consuming flow is:

1. VCN 4.0.5 code includes this shift/mask header together with the matching offset header.
2. Code reads an MMIO register value, modifies fields using the `MASK` and `SHIFT` constants, and writes the value back through AMDGPU register access helpers.
3. Status and interrupt paths read fields such as JPEG interrupt status, memcheck status, clean status, power status, UMSCH busy/status, or MES cache-operation completion bits to drive polling, interrupt acknowledgement, reset, preemption, and scheduling decisions.
4. Setup paths write fields such as VMIDs, BAR low/high values, ring-buffer pointers, doorbell routing, clock-gating controls, power-gating controls, address-mode/tiling configuration, and MES local aperture/base/mask controls.

Because all behavior is indirect, a wrong field constant does not alter this header's control flow; it alters the hardware control flow reached by consumers.

## State And Data Effects

This chunk defines no mutable software state. Its constants are used to manipulate hardware state in VCN/JPEG/UVD registers.

State represented by the visible fields includes:

- Memory-interface routing and byte-swap state for VCPU, command, instruction, database, prefetch, ring-buffer, and media paths.
- VMID selection for ring buffers, IBs, JPEG decode/encode, preemption, VCPU cache, and MES data-cache accesses.
- JPEG decode configuration: ring-buffer addresses and pointers, picture dimensions, chroma format, sampling factors, quantization table selection, output buffers, pitch, address mode, tiling, and command/index/data windows.
- Interrupt state: JPEG core interrupts, common JPEG system interrupts, memcheck interrupts, UMSCH system interrupts, master interrupt enable, IH routing/control, and ack/status fields.
- Error and reset state: JPEG soft-reset status, JRBC soft reset/status, RAS controls, memcheck clamping/safe-address controls, VCPU error-detection ranges and fault address/instruction data, and MES reset/control fields.
- Power and clock state: JPEG/UVD power status, PGFSM config/status, DPG pause/LMA controls, clock-gating gates/status/memory controls, clock deep-sleep controls, and DLDO config/status.
- Scheduler state: UMSCH/MES mailboxes, AGDB write pointers and masks, ring bases/sizes/pointers, doorbell controls, ring enable/write-pointer controls, busy flags, priorities, and MES machine/control registers.
- 64-bit address state split across low/high BAR macros. These fields must be programmed coherently as low/high pairs by consumers.

## Dependencies

- The matching offset header is expected to provide register addresses for the same register names. This file supplies only field positions and masks.
- Consumers depend on C preprocessor token names remaining exact. AMDGPU code commonly uses register-update macros that paste register and field tokens together, so spelling is part of the API.
- The fields are meaningful only with AMDGPU/VCN MMIO access helpers and the correct VCN 4.0.5 base-address tables selected for the ASIC.
- Interrupt-related fields depend on the larger AMDGPU interrupt handler/IH infrastructure. This chunk exposes enable/status/ack/data fields but not the handlers that interpret them.
- Ring-buffer and scheduler fields depend on surrounding VCN/JPEG firmware and command submission code. This chunk defines pointer, size, base, mailbox, doorbell, and priority fields but not command formats.
- Address, VMID, tiling, and cache-policy fields depend on GPU memory-management and VM setup code elsewhere in the driver.
- Power, reset, and clock-gating fields depend on the VCN power-management and clock-control paths that sequence hardware safely.

## Risks And Invariants

- Numeric field fidelity is the main invariant. Any mask or shift change can silently corrupt MMIO field programming while preserving compilation.
- Masks and shifts must agree. For example, single-bit enable/status fields use one-bit masks at the shifted position, while 64-bit BAR halves expose full 32-bit masks. A stale shift with a regenerated mask would be hard to catch by type checking.
- Low/high address pairs must be treated as paired halves. Many `*_64BIT_BAR_LOW` and `*_64BIT_BAR_HIGH` groups expose full `0xFFFFFFFFL` fields and are unsafe if only one half is updated.
- Interrupt enable/status/ack groups are intentionally parallel. Renaming or dropping one bit in only one of `*_EN`, `*_STATUS`, or `*_ACK` can break interrupt masking or acknowledgement.
- Repeated instance families are easy to confuse: JPEG versus JPEG2, JRBC versus EJRBC, decode versus encode swap controls, and `RB`, `RB1` through `RB4`, `UMSCH_RB`, and AGDB doorbell groups.
- The `VCN_MES_DC_OP_CNTL` group contains both `DEPRECATED` and misspelled `DEPRACATED` field names. The spelling appears in generated macro API and must not be normalized casually because consumers may reference the generated token.
- `UVD_PF_STATUS` is a dense status register with many separate status bits. Polling code must use exact masks because unrelated status bits share the same word.
- Many fields named `DATA`, `ADDR`, `MASK`, or `APERTURE` are generic within their register context. Automated documentation or wrappers must keep the register prefix to avoid ambiguous symbols.
- This chunk is not a standalone header slice. It starts after the file's include guard and prior address-block content, and it ends before the cprs64/MES address block and include guard close.

## Unresolved Cross-Chunk References

- The `uvd_lmi_adpdec` block begins before line 4741. Earlier LMI status/perfmon and other adapter fields are outside this chunk.
- The `uvd_vcn_cprs64dec` block continues after line 7308 with local scratch base fields, performance, interrupt-data, and later MES/cprs64 definitions.
- The next address block, `uvd_vcn_hypdec`, begins after this range and is not covered here.
- The matching VCN 4.0.5 offset header is outside this chunk, so absolute register offsets and base-index selections cannot be validated here.
- Driver code that sequences JPEG ring setup, preemption, memory-interface programming, clock/power gating, UMSCH scheduling, MES reset, and interrupt processing is outside this generated header slice.
- The generator database for VCN 4.0.5 is not visible. The source of naming quirks, reserved/deprecated fields, and repeated low/high/address-mode patterns remains external.
