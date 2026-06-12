# Chunk Research: chunk_a37b0cf68c2c_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h`
Line range: 7206-8262

## Scope

This chunk is the final segment of the generated-style AMD VCN 5.3.0 shift/mask header. It contains only C preprocessor `#define` constants for register bit fields, grouped by address-block comments. There are no functions, structs, enums, executable branches, local variables, or include directives in this range.

The chunk starts in the middle of `JPEG_MEMCHECK_SYS_INT_ACK2`: the field shifts and the first six masks for that register are immediately before line 7206, while this chunk begins with the remaining write-error masks. The chunk ends with the file-level `#endif` at line 8262.

## APIs and Macro Surface

The exported API is the standard AMD register-header field macro convention:

- `<REGISTER>__<FIELD>__SHIFT` for bit positions.
- `<REGISTER>__<FIELD>_MASK` for pre-shifted field masks.

Consumers combine these masks with register offset macros from `vcn_5_3_0_offset.h` and AMDGPU register access helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC24_JPEG_DPG_MODE`, and related macros.

Major macro families in this chunk:

- JPEG interrupt and arbitration fields, lines 7206-7236: tail masks for `JPEG_MEMCHECK_SYS_INT_ACK2`, master interrupt enable/overrun fields in `JPEG_MASTINT_EN`, interrupt-handler metadata fields in `JPEG_IH_CTRL`, and `JRBBM_ARB_CTRL` drop controls.
- JPEG clock-gating, memory power, and performance fields, lines 7239-7335: `JPEG_CGC_GATE`, `JPEG_CGC_CTRL`, `JPEG_CGC_STATUS`, JPEG common/decoder/encoder CGC memory controls, `JPEG_PERF_BANK_CONF`, event selectors, and four 32-bit counter registers.
- VCN UMSCH decode fields, lines 7338-7557: UMSCH/MES control, reset, busy, AGDB write pointers, mailbox and response registers, ring-buffer base/size/read/write pointers, master interrupt/IH/sys-int fields, context ID, GPUVM/drop force controls, and MES soft reset.
- VCN MES CPRS64 decode fields, lines 7560-8097: MES program/intr/vector starts, pipe controls and priorities, interrupt state, scratch and machine CSR-like status registers, cache operation controls, cycle/time/instruction counters, GP registers, local aperture mappings, performance count control, interrupt data words 16-31, and data-cache apertures 0-15.
- VCN MES hypervisor decode fields, lines 8100-8143: instruction/data cache base aliases, VMID/cache policy/execute-disable controls, and instruction/data memory bounds.
- SMI/LMI adapter fields, lines 8146-8259: eight MMSCH non-cacheable 64-bit BAR low/high pairs, per-BAR VMIDs, MMSCH LMI control, MMSCH LMI status/error fields, active PF/VF identifier, and UMSCH LMI clean-status bits.

One direct in-tree consumer in this generation is `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_3_0.c`, which includes this header and uses the `JPEG_CGC_GATE` and `JPEG_CGC_CTRL` masks/shifts to enable or disable JPEG clock gating and DPG clock-gating setup.

## Control Flow

There is no C control flow in the chunk. The implied control flow is hardware sequencing performed by callers:

- JPEG clock-gating code reads `regJPEG_CGC_CTRL`, sets or clears `JPEG_CGC_CTRL__*_MODE` fields, then writes `regJPEG_CGC_GATE` masks to gate or ungate the JPEG decoder, encoder, JMCIF, and JRBBM clocks.
- Interrupt setup code can use `JPEG_MASTINT_EN`, `JPEG_IH_CTRL`, `VCN_UMSCH_MASTINT_EN`, `VCN_UMSCH_IH_CTRL`, and `VCN_UMSCH_SYS_INT_*` masks to configure, inspect, acknowledge, and route interrupt state.
- UMSCH/MES boot or diagnostic flows would program base addresses, ring pointers, mailbox data, cache invalidation/priming fields, reset bits, and pipe activity/halt/step controls in a hardware-defined order outside this header.
- Aperture programming is represented as repeated base/mask/control triples where callers must set base and mask values together with VMID and bypass control fields.

## State Represented

This chunk models hardware register state, not software-owned memory state.

Important state categories include:

- JPEG error and interrupt state: memory-check ACK bits for JPEG read/write errors, interrupt overrun reset/status, IH VMID/user-data/ring ID, and JRBBM request-drop controls.
- JPEG clock and memory power state: gate bits for `JPEG0_DEC`, `JPEG_ENC`, `JMCIF`, and `JRBBM`; dynamic clock mode and clock delay timers; active status bits; light-sleep/deep-sleep/shutdown/software-light-sleep enables for common, decoder, and encoder memories.
- JPEG performance state: four event selector bytes, reset/peek/concatenate/core-select controls, and four 32-bit performance counter values.
- UMSCH scheduler state: pipe ID, performance pipe selection, RAM clock-gating disable, busy bits for scratch RAM/instruction cache/data cache/load/mutex/thread/message/TC/DMA, AGDB write pointers, mailbox payloads, ring-buffer address and pointer fields, interrupt enables/status/ACK/source bits, context ID, and soft reset.
- MES execution state: program counter/vector starts, pipe reset/active bits, halt/step controls, pipe priority counters, interrupt masks/pending state, scratch/indexed data, instruction pointer, machine status/cause/bad-address/IP counters, cache operation flags, cycle/time/retired-instruction counters, vendor/arch/implementation/hart IDs, GP registers, local instruction/scratch apertures, and DC aperture table entries.
- Virtualization and memory mapping state: VMID fields, cache policy bits, execute-disable bit for instruction cache base control, data/instruction memory bounds, MMSCH non-cacheable BAR addresses, MMSCH NC VMIDs, MMSCH VM/coherency/privileged/swap/read/write/drop controls, active PF/VF ID, and LMI clean/error status.

## Dependencies

Useful interpretation depends on generated companion headers and driver code outside this chunk:

- Register offset macros such as `regJPEG_CGC_GATE`, `regJPEG_CGC_CTRL`, `regVCN_UMSCH_MES_CNTL`, `regVCN_MES_DC_APERTURE0_BASE`, `regVCN_MES_IC_BASE_LO`, `regUVD_LMI_MMSCH_CTRL`, and `regUVD_UMSCH_LMI_STATUS` are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_offset.h`.
- Runtime register access policy, locking, polling, and power-management sequencing live in AMDGPU driver files, not in this header. The visible JPEG clock-gating use is in `jpeg_v5_3_0.c`.
- UMSCH firmware and API semantics are defined elsewhere, for example in AMDGPU UMSCH MM code and `umsch_mm_4_0_api_def.h`; this chunk only exposes register field positions.
- Field encoding meanings for multi-bit values such as VMID, cache policy, bypass mode, priority, redo latency, swap mode, and aperture mode are not documented in this slice.
- Similar macro names exist in sibling VCN generation headers, but field placement differs across generations, especially for JPEG clock-gating layouts.

## Risks and Edge Cases

- The chunk starts mid-register. Treating line 7206 as the beginning of `JPEG_MEMCHECK_SYS_INT_ACK2` would miss the corresponding shift definitions and earlier read-error masks from the previous chunk.
- This is generated hardware-description data. Manual edits to masks or shifts can silently corrupt MMIO programming.
- Some constants use high bits such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`; downstream code should use unsigned 32-bit register values and avoid signedness-sensitive arithmetic.
- Multi-bit fields are not self-validating. Callers must mask or range-check values before shifting into fields such as `INT_OVERRUN`, `IH_USER_DATA`, `REDO_LATENCY`, `MesThreadBusy`, `CACHE_POLICY`, `VMID`, and BAR/aperture fields.
- Repeated aperture groups and mailbox/register pairs are easy to misindex. `VCN_MES_DC_APERTURE0` through `15` all share the same base/mask/control shape, and `UVD_LMI_MMSCH_NC0` through `7` are low/high BAR pairs with a packed VMID register.
- Alias-style registers share field names and likely offsets through the companion offset header, for example `VCN_MES_INTR_ROUTINE_START`/`VCN_MES_MTVEC_LO`, `VCN_MES_IC_BASE_LO`/`VCN_MES_MIBASE_LO`, and `VCN_MES_DC_BASE_LO`/`VCN_MES_MDBASE_LO`. Deduplicating names would break source compatibility.
- `VCN_MES_DC_OP_CNTL` includes both `DEPRECATED` and misspelled `DEPRACATED` field names; this appears to be generated ABI surface and should not be normalized without auditing users.
- The final `#endif` belongs to the whole header, not to an address block in this chunk. Any automated merge/report logic should preserve that file-boundary meaning.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `JPEG_MEMCHECK_SYS_INT_ACK2`, including all `__SHIFT` definitions and read-error masks, is before line 7206.
- Earlier chunks in the same file contain the primary VCN/UVD/SUVD register fields that contextualize the scheduler, memory, and JPEG blocks in this final chunk.
- Companion offset header: every mask/shift macro here needs a matching `reg...` offset and `_BASE_IDX` definition from `vcn_5_3_0_offset.h` to be usable for MMIO access.
- Driver code outside this chunk determines actual sequencing for UMSCH/MES boot, firmware mailbox use, cache invalidation, interrupt routing, aperture setup, and LMI clean/error polling.
- Hardware documentation or generator source is needed to resolve the exact meaning of encoded values and status bits that are named but not enumerated here.
