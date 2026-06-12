# Chunk Research: chunk_e6d583d79cbc_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 93651-96087

## Scope

This chunk is a middle slice of the generated NBIO 2.3 shift/mask header. It contains only C preprocessor `#define` constants for bit shifts and masks under the `BIF_CFG_DEV0_EPF1_1_*` PCI configuration-space register family. There are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the `BIF_CFG_DEV0_EPF1_1_COMMAND` register definition, after earlier command-field shift macros have already appeared. It then covers the EPF1 function's conventional PCI header fields, PCI/PCIe capability structures, many PCIe extended capabilities, SR-IOV fields, and a GPU IOV vendor-specific capability area. The chunk ends inside `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW3`: the visible final line defines only the `DW3` shift, while the matching mask is on the next line outside the requested range.

## APIs And Data Defined

- The exported API surface is generated macro data. Each field usually has a pair of macros named `BIF_CFG_DEV0_EPF1_1_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF1_1_<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,096 visible `#define` lines. The values are integer bit positions such as `0x0`, `0x10`, or `0x1f`, and mask literals such as `0x000000FFL`, `0xFFFF0000L`, and `0xFFFFFFFFL`.
- Early fields describe standard PCI configuration header semantics: command/status bits, revision/class/prog-if bytes, cache-line and latency bytes, header/BIST fields, six base address registers, subsystem adapter ID, ROM base, capability pointer, interrupt line/pin, and min/max latency.
- PCI capability macros cover vendor capabilities, PMI power-management capability/status-control, PCIe capability, device/link capabilities and controls, MSI/MSI-X message control/address/data/mask/pending fields, and standard PCIe link/device status fields.
- Extended capability macros cover vendor-specific capability headers, virtual channel resources, device serial number, advanced error reporting status/mask/severity/header-log/TLP-prefix fields, resizable BAR controls, power budgeting, dynamic power allocation, secondary PCIe link control, lane error status, equalization controls for lanes 0-15, ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data-link feature, 16GT PHY/link/equalization/parity status, PCIe margining for lanes 0-15, and VF resizable BAR controls.
- The GPU IOV vendor-specific area defines fields for GPUIOV capability headers, SR-IOV shadow state, interrupt enable/status for GFX/UVD/UVD1/VCE/HVVM events, reset control, HVVM mailbox dwords for VF/PF transmit-ack and receive-valid bits, context and frame-buffer accounting, scheduler offsets, LFB region limits, P2P over XGMI enable bits, VF0-VF30 frame-buffer size/offset entries, and the beginning of UVDSCH/VCESCH/GFXSCH/UVD1SCH scheduler dword fields.

## Control Flow

There is no direct runtime control flow in this chunk. The macros influence control flow only when included by C sources that perform register reads, writes, or read-modify-write updates.

The typical consuming flow is:

1. A source file includes `nbio_2_3_offset.h`, `nbio_2_3_default.h`, and `nbio_2_3_sh_mask.h`.
2. Code selects a register address from the matching offset header, commonly via `mm...`, `cfg...`, `smn...`, `SOC15_REG_OFFSET(...)`, `RREG32*`, or `WREG32*` helpers.
3. Field helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and `WREG32_FIELD15` paste a register and field name into the `__SHIFT` and `_MASK` macros defined here.
4. The resulting bit operations produce a register value for hardware read-modify-write, capability parsing, interrupt setup, power management setup, PCIe link/device configuration, SR-IOV setup, or virtualization mailbox handling.

Because this is generated macro data, an incorrect bit position or mask can redirect only part of a write while leaving the register address correct, which is harder to detect than a compile-time missing macro.

## State And Data Effects

- The chunk has no mutable state and performs no I/O by itself.
- Its constants describe packed hardware state in NBIO/PCI configuration registers.
- Consumer state affected by these definitions includes PCI command/status flags, power-management state, PCIe device/link capability and status interpretation, MSI/MSI-X configuration, AER reporting, lane equalization and margining state, ATS/PASID/page-request capability state, SR-IOV VF counts and BAR layout, VF resize BAR controls, GPUIOV interrupt state, HVVM mailbox handshakes, VF frame-buffer allocation, scheduler table offsets, and P2P over XGMI enablement.
- Several fields are full-register payloads with `0xFFFFFFFFL` masks, such as message addresses, AER header logs, TLP prefix logs, serial-number dwords, multicast address/receive/block fields, VF BAR address fields, and scheduler dwords.
- Repeated per-lane and per-VF definitions encode a positional contract. For example, lane 0-15 equalization/margining fields reuse a common bit layout, while VF0-VF30 frame-buffer entries all use low 16 bits for size and high 16 bits for offset.

## Dependencies

- The companion address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; matching defaults are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`.
- Direct include users visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- Field access depends on AMDGPU/SOC15 helper macros that concatenate register and field tokens with `__SHIFT` and `_MASK` suffixes. Exact spelling of every macro is therefore part of the compile-time API.
- The chunk is inside the file-level include guard `_nbio_2_3_SH_MASK_HEADER`, which opens near the top of the file and closes far outside this requested range.
- Hardware semantics come from the generated ASIC register database, not from local comments; this chunk exposes field names and bit layouts but not access permissions, side effects, or reset behavior beyond what can be inferred from names and companion default macros.

## Risks And Invariants

- Bit exactness is the main invariant. A one-bit error in a `__SHIFT` or `_MASK` macro can corrupt adjacent PCIe capability fields or make a status bit appear permanently clear/set to callers.
- Shift/mask pairs must remain aligned. Automated validation must account for range boundaries because this chunk begins after the start of `COMMAND` and ends before the `UVD1SCH_DW3` mask.
- Token-pasting consumers require stable register and field names. Renaming, reordering suffixes, or changing `BIF_CFG_DEV0_EPF1_1` to a neighboring function prefix can break compilation or silently target the wrong generated field family.
- Repeated lane, BAR, VF, and scheduler blocks are easy to corrupt by copy/paste. The numeric masks often repeat intentionally, but the embedded lane/VF/register names must still advance correctly.
- Some fields represent write-sensitive control or status paths, including FLR initiation, link disable/retrain, AER status, MSI/MSI-X masks, SR-IOV enable/VF count, reset control, interrupt status, and mailbox acknowledge/valid bits. Consumers need the access rules from surrounding driver logic or hardware documentation before modifying them.
- Several capability-list fields use `CAP_ID`, `CAP_VER`, and `NEXT_PTR` layouts. Bad masks could break PCIe capability traversal even if ordinary register access still compiles.
- GPUIOV mailbox dword fields pack two bits per VF and include PF bits at the top of dword 2. Off-by-one VF numbering would create host/guest synchronization failures that may only reproduce under SR-IOV virtualization.

## Unresolved Cross-Chunk References

- Lines before 93651 contain the `BIF_CFG_DEV0_EPF1_1_COMMAND` comment anchor and the first command-field shifts for `IO_ACCESS_EN` through `SERR_EN`.
- Line 96088 contains the missing `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW3__DW3_MASK`, and following lines contain the rest of the UVD1 scheduler dwords and any later register families.
- Absolute register addresses are outside this chunk and must be resolved through `nbio_2_3_offset.h`; reset/default values require `nbio_2_3_default.h`.
- The C code that actually programs these fields is outside this header, especially NBIO setup, SMU power management, PCIe link management, and `mxgpu_nv` SR-IOV mailbox paths.
- Access permissions, write-one-to-clear status behavior, ordering requirements, and virtualization ownership rules are not represented in the shift/mask macros and must be resolved from hardware docs or consuming driver code.
