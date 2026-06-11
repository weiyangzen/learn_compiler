## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is an AMDGPU hardware register bitfield header for NBIO 7.4. It defines preprocessor constants for register field shifts and masks, not executable logic. The visible content covers PCI/PCIe configuration-space style registers for at least two address blocks: `nbio_pcie0_pswuscfg0_cfgdecp` and the beginning of `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`.

Important symbols follow a generated naming convention: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Examples include `PSWUSCFG0_COMMAND__BUS_MASTER_EN_MASK`, `PSWUSCFG0_LINK_STATUS__NEGOTIATED_LINK_WIDTH_MASK`, and `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL__INITIATE_FLR_MASK`. These constants are intended for read-modify-write operations, field extraction, and hardware capability/status decoding.

The first large block defines masks for a PCIe bridge/root-port-like configuration space: vendor/device IDs, command/status, class/revision fields, bridge bus numbering, I/O and memory base/limit windows, PM capability, PCIe capability, MSI, vendor-specific capabilities, virtual channel, device serial number, AER, ACS, multicast, LTR, ARI, L1 PM substate, ESM, data link feature, 16GT PHY/equalization, and lane margining controls/status for lanes 0-15. Many repeated lane macros encode identical layouts per lane.

The second visible block begins endpoint function configuration for `BIF_CFG_DEV0_EPF0_0_*`. It repeats standard PCI configuration fields and endpoint BAR-related definitions such as `BASE_ADDR_1` through `BASE_ADDR_6`, `ROM_BASE_ADDR`, MSI/PM/PCIe capability fields, and endpoint-specific PCIe controls. A visible difference from the `PSWUSCFG0` bridge control definitions is `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL__INITIATE_FLR_MASK`, while the earlier bridge-like `PSWUSCFG0_DEVICE_CNTL` uses `BRIDGE_CFG_RETRY_EN`.

Dependencies are purely preprocessor-level. The header has an include guard `_nbio_7_4_SH_MASK_HEADER` and depends on consumers combining these masks with register address definitions from companion `*_d.h` or offset headers, though those are not visible here. It does not include other headers in this chunk.

Integration role: AMDGPU NBIO and PCIe setup code can include this file to program ASIC-specific registers without hardcoded bit positions. Because this is ABI/binary-tooling-relevant hardware interface data, correctness of every mask and shift is critical: an incorrect value can change PCIe link control, power management, interrupt delivery, error reporting, reset, or address-window behavior.

Risks are mostly generated-header risks: duplicated layouts can hide copy/paste or generator errors, masks with `L` suffix depend on expected integer width in C expressions, and fields named `RESERVED` are still exposed as writable-looking masks. The chunk is also partial and ends mid-token at `#define BIF_CFG_DEV0_EPF0_0_DEVI`, so no conclusion should be drawn about the remainder of the file.

Study notes: read this as a hardware schema rather than normal C code. Group macros by register prefix, pair each `SHIFT` with its matching `MASK`, and compare bridge-oriented `PSWUSCFG0_*` fields with endpoint-oriented `BIF_CFG_DEV0_EPF0_0_*` fields when studying AMDGPU PCIe initialization paths.
