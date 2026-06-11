## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a C preprocessor register-field mask/shift header for AMD NBIO 7.7.0 PCIe/BIF configuration registers. It contains no executable code, only `#define` constants mapping register bitfields to `__SHIFT` offsets and `_MASK` values.

Important visible symbol groups:

- `BIFPLR2_0_*`: tail end of PCIe lane margining for lanes 13-15, CCIX/ESM capability and control fields, ESM lane equalization presets for 20GT/25GT, and PCIe 32GT link capability/control/status fields.
- `BIFPLR3_0_*`: large register namespace for `addressBlock: nbio_pcie0_bifplr3_cfgdecp`, covering PCI config-space style fields: vendor/device IDs, command/status, class/revision, bridge windows, capability pointers, power management, PCIe device/link/slot/root capability/control/status, MSI, SSID, VSEC, VC, serial number, AER, ACS, multicast, L1 PM substates, DPC/RP PIO error logging, ESM, DLF, 16GT PHY/equalization, and margining registers.
- Repeated per-lane fields follow a strict naming pattern, e.g. `BIFPLR3_0_PCIE_LANE_0_EQUALIZATION_CNTL__DOWNSTREAM_PORT_TX_PRESET__SHIFT` through lane 15, and `BIFPLR3_0_LANE_N_MARGINING_LANE_CNTL/STATUS`.

Dependencies are implicit: consumers must include this header alongside the matching address-definition header that provides register offsets. The constants are intended for low-level AMDGPU/NBIO register programming helpers that combine masks and shifts to read, write, or decode hardware fields.

Integration role: this header is ABI/binary-tooling relevant because these values describe hardware register layouts. Driver code, debug tooling, register dumps, and firmware-facing paths may rely on exact bit positions. The naming convention separates register block, register name, field name, and whether the constant is a shift or mask.

Risks:

- Any incorrect mask/shift silently targets the wrong hardware bits.
- Many repeated lane definitions make copy/paste or generator errors hard to spot manually.
- Some fields use 16-bit masks and others 32-bit masks with `L` suffixes; consumers should use suitably wide integer types.
- The chunk starts and ends mid-file, so include guards, provenance, generation comments, and adjacent register definitions are not visible.

Study notes: treat this as generated hardware metadata, not hand-authored logic. Useful review strategy is pattern validation: verify lane `0..15` definitions are consistent, compare mask width against shift/range, and cross-check capability blocks against PCIe/CCIX/AER/DPC layout expectations or the matching hardware spec.
