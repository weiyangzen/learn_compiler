## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMD NBIO 7.7.0 register bitfield header. It contains only C preprocessor constants: `*_SHIFT` bit offsets and `*_MASK` bit masks for PCI/PCIe configuration-space and extended-capability registers exposed through NBIO BIF port/root blocks.

Important symbol families visible here:

- `BIFPLR4_*`: a large complete-looking block for `addressBlock: nbio_pcie1_bifplr4_cfgdecp`.
- `BIFPLR5_*`: begins the next repeated block, `addressBlock: nbio_pcie1_bifplr5_cfgdecp`, and is cut off mid-definition.
- Conventional PCI config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision fields, BARs, bridge bus ranges, IO/memory/prefetchable limits, interrupt line/pin.
- PCIe capability fields: `PCIE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_STATUS`, `SLOT_*`, `ROOT_*`, `DEVICE_CNTL2`, `LINK_STATUS2`.
- Advanced PCIe capabilities: MSI, SSID, MSI mapping, vendor-specific capability, virtual channel, device serial number, AER, secondary PCIe, ACS, multicast, LTR, ARI, DPC, ESM, DLF, 16GT PHY, margining, CCIX.
- Per-lane repeated fields for lanes 0-15: equalization controls, 16GT presets, 20GT/25GT ESM presets, and margining control/status.

The constants encode register layout, not behavior. Driver code elsewhere likely combines these masks and shifts with MMIO/config-space read-modify-write helpers to extract or set fields. Examples of high-risk control bits include `BIFPLR4_COMMAND__BUS_MASTER_EN_MASK`, `BIFPLR4_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`, `BIFPLR4_LINK_STATUS__DL_ACTIVE_MASK`, `BIFPLR4_PCIE_UNCORR_ERR_*`, `BIFPLR4_PCIE_DPC_*`, and `BIFPLR4_PCIE_CCIX_ESM_STATUS__ESM_CURRENT_DATA_RATE_MASK`.

Dependencies are purely textual: this header depends on consumers knowing the matching register addresses from companion headers or tables. It does not include functions, structs, types, or includes in the visible chunk. The `L` suffix on masks means these expand as long integer constants, so consumers should still use the expected register-width types when composing values.

Integration role: this file is ABI/binary-tooling relevant because the values define the exact hardware register bit layout used by the AMDGPU kernel driver. Any mismatch can cause incorrect PCIe capability reporting, bad link training/equalization programming, broken error handling, or unsafe bridge/root-port configuration.

Risks and study notes:

- The file is highly repetitive and probably generated; manual edits are risky.
- `*_MASK_MASK` names are intentional for registers whose field name is itself `*_MASK`, such as `BIFPLR4_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`.
- Many fields are write-sensitive status/control bits; users must verify whether status bits are read-only, write-1-to-clear, or read/write in the hardware spec before using masks.
- The chunk begins in the middle of `BIFPLR4_COMMAND` and ends in the middle of `BIFPLR5_PREF_BASE_UPPER`, so include guards, address definitions, earlier `BIFPLR4` fields, and the rest of `BIFPLR5` are not visible here.
- Repeated lane/register patterns make copy-paste or generator bugs plausible; validation should compare against the authoritative NBIO register spec, not just neighboring definitions.
