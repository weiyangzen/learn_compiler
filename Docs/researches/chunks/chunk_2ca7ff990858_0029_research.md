# Chunk Research: chunk_2ca7ff990858_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 69225-71656

## Scope

This chunk is a middle slice of the generated NBIO 4.3.0 shift/mask header. It contains C preprocessor constants for PCIe/BIF configuration-space bitfields under `BIF_CFG_DEV0_EPF0_*`, primarily virtual functions on device 0, endpoint function 0.

The range starts at the tail of `BIF_CFG_DEV0_EPF0_VF2_1_RTR_DATA2`, fully covers the address blocks for `nbio_nbif0_bif_cfg_dev0_epf0_vf3_bifcfgdecp`, `vf4_bifcfgdecp`, and `vf5_bifcfgdecp`, then starts the `vf6_bifcfgdecp` block through most of `BIF_CFG_DEV0_EPF0_VF6_1_LINK_CNTL`. It ends before the final `DRS_SIGNALING_CONTROL_MASK` line for that register and before the rest of VF6.

The chunk is data-only C preprocessor content. It defines no functions, structs, enums, inline helpers, or executable statements.

## APIs And Data Defined

- The public API surface is 2,143 visible `#define` constants across 277 register-name groups.
- Constants follow the generated naming pattern `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>_MASK`.
- There are 1,072 visible shift constants and 1,071 visible mask constants. The mismatch is caused by the requested range ending after `BIF_CFG_DEV0_EPF0_VF6_1_LINK_CNTL__LINK_AUTONOMOUS_BW_INT_EN_MASK` but before `BIF_CFG_DEV0_EPF0_VF6_1_LINK_CNTL__DRS_SIGNALING_CONTROL_MASK`.
- The leading VF2 fragment defines `RTR_DATA2` fields: `FLR_TIME` at shift `0x0` with mask `0x00000FFFL`, and `D3HOTD0_TIME` at shift `0xc` with mask `0x00FFF000L`.
- The complete VF3, VF4, and VF5 blocks repeat the same PCI/PCIe configuration layout: vendor/device ID, command/status, revision/class/header/BIST, BARs, subsystem ID, ROM base, interrupt fields, PCIe capability registers, MSI/MSI-X registers, vendor-specific capability, AER registers, header/TLP prefix logs, ARI capability/control, and readiness-time reporting (`RTR_DATA1`/`RTR_DATA2`).
- The VF6 block begins with the same layout but is only visible through classic PCI config fields and first PCIe capability registers: vendor/device ID through `LINK_CNTL`. Later VF6 registers are outside this chunk.

Notable register families in the chunk:

- Basic PCI config identity and access control: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `HEADER`, `BIST`, six `BASE_ADDR_*` BAR registers, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, min grant, and max latency.
- PCIe capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and MSI-X capability data: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data registers, 32-bit and 64-bit mask/pending registers, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- PCIe extended capabilities: vendor-specific capability header/data, AER capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, four PCIe header log registers, four TLP prefix log registers, ARI capability/control, and readiness-time reporting.
- Error fields include DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal uncorrectable/correctable errors, MC blocked TLP, atomic op egress blocked, TLP prefix blocked, poisoned TLP egress blocked, receiver error, bad TLP/DLLP, replay rollover, advisory non-fatal, corrected internal, header log overflow, and atomic op blocked.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by NBIO, SMU, and register-access code.

The typical consuming flow is:

1. A C source includes `nbio/nbio_4_3_0_offset.h` and `nbio/nbio_4_3_0_sh_mask.h`.
2. Code uses a register offset macro from the matching offset header to select a hardware register.
3. Code uses the corresponding `__SHIFT` and `_MASK` macros from this header to compose, extract, or update a bitfield value.
4. The composed value is passed to MMIO/SMN register access helpers or used in tables that describe NBIO register programming.

This chunk affects control flow only indirectly. If a mask or shift is wrong, later code may enable, disable, poll, or clear the wrong hardware bit, changing PCIe link training, FLR behavior, MSI/MSI-X setup, AER reporting, or VF configuration behavior.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register state for NBIO PCIe virtual-function configuration windows.
- Consuming writes can affect VF PCI command enables, bus mastering, interrupt disable state, BAR/ROM config fields, link control, completion timeout control, MSI/MSI-X controls, AER masks/severity, ARI controls, and readiness-time reporting fields.
- Consuming reads can decode status state such as PCI status errors, pending transactions, link speed/width/training state, advanced error status, MSI pending bits, and readiness timing validity.
- Many field layouts are repeated identically across VF3, VF4, and VF5, and partly repeated for VF6. That repetition is part of the hardware ABI: the VF number embedded in the macro name is semantically significant even when field positions and masks are identical.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c` includes this header with the matching `nbio_4_3_0_offset.h`.
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c` also include this header and its matching offset header.
- Display resource files include the matching offset header for NBIO 4.3.0, but this chunk only establishes bitfield masks/shifts; absolute register addresses come from `nbio_4_3_0_offset.h` and SoC access helpers outside this range.
- Nearby generated contracts include NBIO default-value headers such as `nbio_6_1_default.h` and similar ASIC revision headers, but those are separate hardware contracts and should not be assumed equivalent to NBIO 4.3.0.
- Register access depends on AMDGPU/NBIO helper layers that know how to read, write, and update SMN/MMIO registers. Those helper APIs are outside this chunk.

## Risks And Invariants

- Exact macro names are part of the API. Token-pasting consumers and table initializers can fail to compile if `BIF_CFG_DEV0_EPF0_VF<N>_1_...` names, field names, or suffix conventions change.
- Exact numeric masks and shifts are hardware ABI data. A one-bit error can silently program a different PCIe control bit or decode an unrelated status bit.
- The VF3, VF4, and VF5 blocks are intentionally repetitive. Mechanical duplicate detection must distinguish expected per-VF repetition from accidental copy/paste errors.
- The chunk is not a complete standalone header slice. It starts after the include guard and ends inside the VF6 block.
- Widths vary between 8-bit, 16-bit, and 32-bit fields, but all constants are C integer macros with an `L` suffix on masks. Consumers must use types wide enough for masks such as `0xFFFFFFFFL` and `0x80000000L`.
- Error status, error mask, and error severity registers have parallel-looking names but different semantics. For example, writing an AER status bit may clear or report hardware status, while writing a mask or severity bit changes reporting policy.
- `DEVICE_CNTL` and `LINK_CNTL` fields can influence hardware behavior such as FLR initiation, payload/read-request sizes, retrain/link disable controls, ASPM/power management, and bandwidth interrupts. Treating them as passive status fields would be unsafe.
- The requested range ends before the `DRS_SIGNALING_CONTROL_MASK` for `VF6_1_LINK_CNTL`, so a local shift/mask pairing check will report an unmatched shift unless it accounts for continuation in the next chunk.

## Unresolved Cross-Chunk References

- Lines before 69225 contain the start of the VF2 block and the preceding register fields for `BIF_CFG_DEV0_EPF0_VF2_1_RTR_DATA2`.
- Lines after 71656 contain the missing `BIF_CFG_DEV0_EPF0_VF6_1_LINK_CNTL__DRS_SIGNALING_CONTROL_MASK`, the rest of VF6, later VF blocks, and the closing region of the generated header.
- The matching offsets for these register names are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`, outside this chunk.
- Reset/default values for comparable register names, if needed, are in generated default headers outside this chunk and may vary by ASIC revision.
- Runtime behavior for register reads/writes is in AMDGPU NBIO, SMU, and lower-level register helper code outside this chunk; this slice alone cannot prove which of the visible fields are actively used on a given ASIC path.
