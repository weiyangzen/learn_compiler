## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for NBIO 7.2.0 PCIe/BIF configuration blocks. It contains only preprocessor constants: `*_SHIFT` values and `*_MASK` values used by driver code to extract, set, or test fields in MMIO/config-space registers.

Important symbol families visible here:

- `BIFPLR2_0_*`: late portion of PCIe ESM, Data Link Feature, 16GT PHY, lane equalization, lane margining, CCIX, and ESM 20GT/25GT definitions.
- `BIFPLR3_0_*`: start of `addressBlock: nbio_pcie0_bifplr3_cfgdecp`, defining PCI/PCIe config-space fields for a bridge/root-port-like function.
- Capability-list headers consistently use `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields with masks like `0x0000FFFFL`, `0x000F0000L`, `0xFFF00000L`.
- Repeated lane definitions cover lanes `0..15` for equalization and margining, with structurally identical fields per lane.
- Error-handling groups include AER fields such as `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, root error command/status, TLP header logs, and DPC/RP PIO status/mask/severity/syserror/exception fields.

Dependencies are implicit: this header is meant to be included by AMDGPU NBIO/PCIe code that already knows the register addresses from companion `*_offset.h` or register-definition headers. It does not declare functions, types, enums, or storage, so its integration role is ABI/hardware-description support rather than executable logic.

Risk areas:

- These constants encode hardware ABI. A wrong mask or shift can silently corrupt PCIe config programming, error reporting, power management, lane training, or capability discovery.
- Many names are mechanically repetitive; copy/paste or generator errors are hard to spot manually, especially across lane `0..15` and ESM speed bitmap ranges.
- Some masks are 16-bit-width fields expressed with `L` suffixes and some are full 32-bit masks. Call sites must use appropriate integer widths and avoid sign/extension assumptions.
- Fields named `RESERVED` are still exposed as full masks in places; driver code should avoid writing reserved bits unless hardware documentation explicitly requires it.

Study notes:

- Read names as `REGISTER__FIELD_{SHIFT|MASK}`.
- The visible `BIFPLR3_0_*` section mirrors PCIe capability layout: base PCI command/status, bridge windows, PM, PCIe capability, MSI, VSEC, VC, DSN, AER, ACS, multicast, L1 PM substates, DPC, and ESM.
- ESM capability registers use one-bit-per-supported-rate encodings, e.g. `ESM_8P0G` through later decimal data rates.
- Lane equalization controls generally pack downstream/upstream TX presets and RX preset hints into low 16-bit fields.
