# Chunk Research: chunk_dde063ef77ee_0058

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 137729-140178

## Scope

This chunk is a generated shift/mask slice for AMD NBIO 7.7.0 PCIe/NBIO configuration-space registers. It contains only C preprocessor `#define` constants and register/address-block comments. There are no functions, structs, enums, conditionals, includes, or executable statements.

The range starts on the final mask for `BIF_CFG_DEV2_RC1_MARGINING_PORT_STATUS`, then covers all visible DEV2 RC1 per-lane PCIe margining control/status fields for lanes 0-15. At line 138020 it enters `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` and defines masks/shifts for a large portion of DEV0 EPF0 PCI configuration space, PCIe capabilities, enhanced capabilities, SR-IOV, lane equalization, PCIe margining, VF resizable BARs, and GPU IOV vendor-specific registers. The chunk ends at `BIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_VCESCH_DW5`, with VCE scheduler DWORDs 6-8 and later GFX scheduler fields immediately after the range.

Within the requested range there are 2,109 visible `#define` lines and 339 visible comment lines. The constants follow the generated convention:

- `REGISTER__FIELD__SHIFT` gives the field starting bit.
- `REGISTER__FIELD_MASK` gives the field mask, usually with an `L` suffix.
- Comment-only register labels group the generated field constants but do not create symbols by themselves.

## APIs And Data Defined

The API surface is a large set of preprocessor symbols used by AMDGPU NBIO register access code. These symbols are field layout data; matching register addresses live in `nbio_7_7_0_offset.h`.

Major visible register families include:

- DEV2 RC1 PCIe margining: `BIF_CFG_DEV2_RC1_MARGINING_PORT_STATUS` tail plus `LANE_0` through `LANE_15` `MARGINING_LANE_CNTL` and `MARGINING_LANE_STATUS`. Each lane uses receiver number, margin type, usage model, and payload/status payload fields with the same bit layout.
- DEV0 EPF0 conventional PCI config header: vendor/device ID, command, status, revision/class/interface bytes, cache line, latency, header, BIST, BAR1-BAR6, CardBus CIS pointer, adapter/subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, grant/latency, vendor capability list, and adapter ID write register.
- Power management and PCIe base capabilities: PMI capability/status-control, PCIe capability, device/link capability/control/status, device/link capability/control/status 2, MSI/MSI-X capability list and message address/data/mask/pending fields.
- PCIe enhanced capabilities: vendor-specific, virtual channel resources, device serial number, advanced error reporting, BAR enhanced capability, power budget, dynamic power allocation, secondary PCIe, access control services, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, data link feature, 16GT PHY, PCIe margining, VF resizable BAR, and GPU IOV vendor-specific capability blocks.
- Repeated per-lane fields: lanes 0-15 for normal equalization control, 16GT equalization control, and margining lane control/status. These repeated macros are lane-specific and are not generic aliases.
- SR-IOV and virtualization fields: SR-IOV capability/control/status and VF count/stride/device/page-size/VF BAR/migration fields; GPU IOV VSEC header, SR-IOV shadow, reset control, HVVM mailbox DWORDs, context/FB allocation, per-VF FB size/offset, UVD scheduler DWORDs, and VCE scheduler DWORDs through DW5.

Notable bitfield patterns in this chunk:

- Capability-list headers commonly expose `CAP_ID`, `CAP_VER`, and `NEXT_PTR` at shifts `0x0`, `0x10`, and `0x14` with masks `0x0000FFFFL`, `0x000F0000L`, and `0xFFF00000L`.
- PCIe lane margining control/status fields use `RECEIVER_NUMBER` at bits 0-2, `MARGIN_TYPE` at bits 3-5, `USAGE_MODEL` at bit 6, and an 8-bit payload at bits 8-15.
- VF resizable BAR control registers repeat `VF_BAR_INDEX`, `VF_BAR_TOTAL_NUM`, `VF_BAR_SIZE`, and `VF_BAR_SIZE_SUPPORTED_UPPER`.
- GPU IOV scheduler DWORD registers expose full 32-bit `DWn` fields with `0xFFFFFFFFL` masks.

## Control Flow

There is no direct runtime control flow in this chunk. Runtime behavior arises when C code includes this header with `nbio_7_7_0_offset.h` and uses AMDGPU register helpers such as `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, or related NBIO access paths.

The typical consuming flow is:

1. NBIO 7.7 code includes the offset header and this shift/mask header.
2. A consumer selects a symbolic register address from `nbio_7_7_0_offset.h`.
3. Field values are encoded or decoded with this chunk's `*_MASK` and `*__SHIFT` symbols, often through token-pasting helper macros.
4. The resulting value is read from or written to PCIe/NBIO configuration space or SOC15 MMIO space.

Because these are preprocessor constants, a wrong field name, shift, or mask usually still compiles if the symbol exists. The failure mode is incorrect hardware programming rather than local C control-flow failure.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. It describes hardware state fields that other driver code may observe or modify.

Hardware state represented here includes:

- PCI config identity, command/status, BAR, ROM, interrupt, and capability-pointer state for DEV0 EPF0.
- PCIe link/device control and status, including maximum payload/read request, error reporting enables, relaxed ordering/no-snoop, link speed/width, ASPM-related controls, retrain/disable controls, slot clock/link training status, and second-generation device/link feature bits.
- Error handling and diagnostics through AER uncorrectable/correctable status, masks, severity, first-error pointer, header logs, and TLP prefix logs.
- MSI and MSI-X address/data/mask/pending state.
- Virtual channel, DPA, DLF, ACS, ATS, PASID, multicast, LTR, ARI, SR-IOV, and VF BAR/resource state.
- Lane training, equalization, 16GT equalization/parity status, and PCIe lane margining controls/status for lanes 0-15.
- GPU IOV state, including VSEC metadata, SR-IOV shadow VF enable/number, soft PF FLR control, HVVM mailbox transmit/receive bits, context layout, total/per-VF frame-buffer allocation, and scheduler payload DWORDs for UVD and VCE.

Field names ending in `STATUS`, `CAP`, `READY`, `VALID`, `ACK`, `PENDING`, `SUPPORTED`, `VERSION`, or `LOG` are likely status/capability/logging fields by naming, while names ending in `CNTL`, `CONTROL`, `COMMAND`, `MASK`, `ENABLE`, `EN`, `BASE_ADDR`, `SIZE`, `OFFSET`, or `DATA_SELECT` are likely control/configuration fields. This chunk alone does not encode access permissions, reset values, write-one-to-clear behavior, or required sequencing.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` directly includes both `nbio/nbio_7_7_0_offset.h` and `nbio/nbio_7_7_0_sh_mask.h`, making this header part of the NBIO 7.7 driver API.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` supplies matching `reg...` addresses and base indexes, for example the DEV2 RC1 lane margining registers and GPU IOV mailbox registers.
- AMDGPU register helper macros outside this chunk provide the actual field composition and MMIO/config-space access behavior.
- Similar definitions exist in other NBIO ASIC versions such as `nbio_7_2_0_sh_mask.h`, `nbio_6_1_sh_mask.h`, and `nbio_4_3_0_sh_mask.h`; those may be useful for cross-version comparison but must not be treated as authoritative for NBIO 7.7.0.
- The authoritative source for these generated constants is likely an ASIC register database or generator outside this repository. This header is a generated contract, not hand-written logic.

## Risks And Invariants

- Numeric fidelity is the core invariant. Any change to a shift or mask can silently corrupt packed PCIe/NBIO fields while leaving the code buildable.
- The range has repeated lane and BAR structures. Search/replace edits can accidentally target lane 10 when lane 1 was intended, or BAR6 when BAR1 was intended, because names differ only by embedded digits.
- Some field names include `_MASK` as part of the register field name, such as AER mask registers, while the generated suffix also ends in `_MASK`. Consumers must distinguish the register's semantic field name from the generated mask suffix.
- PCIe status and AER fields may have write-one-to-clear or hardware-updated semantics in real hardware, but this header does not show that. Consumers should preserve unrelated bits and follow PCIe/NBIO sequencing rules from driver code or hardware documentation.
- SR-IOV and GPU IOV fields affect VF enumeration, BAR sizing, mailbox handshakes, soft PF reset, and frame-buffer partitioning. Misprogramming these fields can affect virtualization isolation or VF visibility.
- The GPU IOV HVVM mailbox has paired transmit/receive valid/ack bits per VF. Incorrect bit selection can acknowledge or signal the wrong VF because DW1 packs two bits per VF across VFs 0-15.
- Full-width scheduler DWORD fields (`UVDSCH_DW*`, `VCESCH_DW*`) have no subfield structure here. Any interpretation of their payload is unresolved in this header and must come from the GPU IOV protocol or driver consumers.
- The chunk starts and ends on partial structures. Chunk-local completeness checks must account for neighboring chunks before flagging missing register comments or continuation fields.

## Unresolved Cross-Chunk References

- Lines 137725-137728 immediately before this chunk define the `BIF_CFG_DEV2_RC1_MARGINING_PORT_STATUS` comment and the `MARGINING_READY`/`MARGINING_SOFTWARE_READY` shifts plus the `MARGINING_READY_MASK`; this chunk only contains the final `MARGINING_SOFTWARE_READY_MASK`.
- Earlier chunks define the start of the DEV2 RC1 PCIe margining enhanced capability and port capability fields before the lane 0-15 control/status blocks visible here.
- Lines after 140178 continue the GPU IOV VCE scheduler with `VCESCH_DW6` through `VCESCH_DW8`, then define `GFXSCH_DW0` through `GFXSCH_DW8`, and then enter the next address block `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`.
- Absolute register addresses, base indexes, and address-space distinctions are outside this chunk and require `nbio_7_7_0_offset.h`.
- Access attributes, reset values, write-clear behavior, hardware sequencing, and GPU IOV scheduler payload formats are not encoded in this chunk.
