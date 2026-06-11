## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.2.0, specifically PCIe/BIF PLR configuration decode blocks. It defines C preprocessor constants for register field shifts and masks, with no functions, types, runtime logic, or includes visible in this chunk.

Purpose: provide symbolic bit positions for low-level driver code that reads, writes, or composes NBIO/PCIe configuration registers. The visible region is dominated by `BIFPLR2_1_*` register fields and begins transitioning into `BIFPLR3_1_*` at the end.

Important symbol groups visible:

- PCI bridge/base configuration: `BIFPLR2_1_PREF_BASE_LIMIT`, `PREF_BASE_UPPER`, `PREF_LIMIT_UPPER`, `IO_BASE_LIMIT_HI`, `CAP_PTR`, `ROM_BASE_ADDR`, interrupt line/pin, bridge control.
- PCI/PCIe capability headers: `VENDOR_CAP_LIST`, `PMI_CAP_LIST`, `PCIE_CAP_LIST`, MSI, SSID, MSI map, vendor-specific enhanced caps, VC caps, serial number, AER, ACS, DPC, L1 PM substates, DLF, PHY 16GT, margining, CCIX.
- PCIe link/device control and status: `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `*_CAP2`, `*_CNTL2`, `*_STATUS2`.
- Error handling/AER: uncorrectable/correctable error status, mask, severity, root error command/status/source ID, TLP header/prefix logs.
- Equalization/margining: repeated lane 0-15 control/status masks for 8GT-style equalization, 16GT presets, PCIe margining, and CCIX ESM 20GT/25GT presets.
- Power management: PMI capability/control and L1 PM substate capability/control fields.
- Advanced fabric/protocol features: ACS, multicast, DPC, data link feature exchange, CCIX/ESM controls.

Dependencies are implicit: consumers must know the register addresses from a paired offset/header file and combine these masks/shifts with MMIO/config-space access helpers elsewhere. This file only supplies field encodings. The `_MASK` values are mostly 16-bit or 32-bit constants with `L` suffixes, and `_SHIFT` values are hexadecimal bit offsets.

Integration role: this is ABI/binary-tooling-relevant hardware interface metadata. Any code using these constants relies on exact bit layout compatibility with the ASIC register specification. The naming convention encodes block/register/field, allowing common AMDGPU helper macros to build register values or extract fields consistently.

Risks:

- This chunk starts mid-definition: the first visible line appears truncated (`E_LIMIT__PREF_MEM_LIMIT_TYPE__SHIFT`) and may belong to a preceding macro name.
- The chunk ends mid-definition at `BIFPLR3_1_DEVICE_ID__DEVICE_ID_MASK`, so the file continues beyond the visible region.
- Manual edits are high risk because single-bit errors in masks/shifts can misconfigure PCIe capabilities, error reporting, power management, link training, or interrupt behavior.
- Repeated lane macros are easy to alter inconsistently; lane 0-15 groups should remain mechanically identical except for lane number.
- Many fields expose control/status behavior where write-one-to-clear or hardware-owned semantics may exist, but those semantics are not visible in this header.

Study notes: read this as a register map, not as executable driver logic. Pair each `*_MASK` with its matching `*_SHIFT`; masks describe the field width and position, shifts describe extraction/insertion offset. For behavioral understanding, inspect the driver code that includes this header and the companion register-address header for `nbio_7_2_0`.
