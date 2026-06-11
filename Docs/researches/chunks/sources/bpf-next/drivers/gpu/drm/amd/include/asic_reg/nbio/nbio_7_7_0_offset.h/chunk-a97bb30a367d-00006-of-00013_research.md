## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

This chunk is a generated AMDGPU ASIC register-offset header for NBIO 7.7.0 PCIe/NBIO blocks. It contains only preprocessor constants: register symbolic names mapped to numeric offsets plus matching `_BASE_IDX` constants, all visible entries using base index `5`.

Important symbol groups visible here:

- `regBIFPLR1_0_*`, ending the BIFPLR1 PCIe root-port capability range, including ESM, DLF, 16GT/32GT link capability/control/status, PCIe margining, CCIX, and per-lane equalization/margining registers.
- `regBIFPLR2_0_*`, `regBIFPLR3_0_*`, and `regBIFPLR4_0_*`, each introduced by comments naming address blocks like `nbio_pcie0_bifplr2_cfgdecp` with base addresses `0x11102000`, `0x11103000`, and `0x11104000`.
- `regBIFP0_0_*`, `regBIFP1_0_*`, `regBIFP2_0_*`, and the start of `regBIFP3_0_*`, representing PCIe direction-port blocks with comments such as `nbio_pcie0_bifp0_pciedir_p` and base addresses from `0x11140000` upward.
- Common PCIe config-space symbols include `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, capability-list registers, MSI fields, PCIe capability registers, AER/error reporting, ACS, multicast, L1 PM substates, DPC, ESM, DLF, CCIX, and speed-specific link registers.
- Common PCIe port-control symbols include `PCIE_LC_*`, `PCIE_TX_*`, `PCIE_RX_*`, flow-control credit registers, link-state registers, strap registers, ECC controls, and error-injection registers.

Several names intentionally share the same offset because they refer to fields packed into the same register word. Examples include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, `MARGINING_PORT_CAP`/`MARGINING_PORT_STATUS`, and many lane control/status pairs. Per-lane equalization registers are also grouped, with multiple lane symbols sharing one offset where a register holds multiple lane fields.

Dependencies are entirely compile-time: this header depends on consumers including it and using the `reg...` macros with AMDGPU register access helpers elsewhere. The chunk itself defines no types, functions, masks, shifts, or access logic. Bitfield interpretation must come from companion headers or code not visible here.

Its integration role is as a hardware ABI map between AMDGPU driver code and NBIO/PCIe register addresses. Driver code can reference stable symbolic names instead of raw offsets when programming PCIe link training, power management, error handling, DPC/AER, CCIX/ESM features, and per-port state.

Risks are typical for generated hardware headers: an incorrect offset or `_BASE_IDX` can cause reads/writes to target the wrong MMIO/register aperture. Shared offsets are not necessarily duplicates, so deduplication or renaming by hand would be unsafe. The chunk also begins and ends mid-file, so include guards, generation provenance, earlier BIFPLR definitions, and the remainder of `BIFP3_0` are not visible.

Study notes: read this file as data, not logic. The naming pattern encodes block instance, PCIe function group, and register purpose. Offsets advance regularly by block: BIFPLR2 starts at `0x400800`, BIFPLR3 at `0x400c00`, BIFPLR4 at `0x401000`; BIFP port blocks similarly step by `0x400`. This regularity is useful for checking generated consistency, but consumers should still use the macros rather than deriving addresses manually.
