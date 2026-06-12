# Chunk Research: chunk_de467892bc55_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`
Line range: 5827-8714

## Scope

This chunk is a generated AMD NBIO 7.0 default-register header slice. It exposes C preprocessor constants only: each visible API is a `#define smn..._DEFAULT <hex-value>` macro giving the reset/default value for an NBIO, PCIe configuration, MSI-X, or PCIe port register. There are no functions, structs, enums, branches, loops, or runtime statements in this range.

The requested range starts in the tail of `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, whose address-block comment and earlier default macros are before line 5827. It ends inside `nbio_pcie0_bifp3_pciedir_p`; the remainder of BIFP3 and later BIFP instances continue after line 8714.

## Macro API Surface

The exported macro surface is organized by generated hardware block prefixes:

- Lines 5827-5887: tail of `smnBIF_CFG_DEV0_EPF7_1_*_DEFAULT`, covering MSI-X, SATA IDP, PCIe vendor-specific, AER, BAR, power-budget, DPA, ACS, and ARI capability defaults.
- Lines 5890-6296: `smnBIF_CFG_DEV1_EPF0_1_*`, `smnBIF_CFG_DEV1_EPF1_1_*`, and `smnBIF_CFG_DEV1_EPF2_1_*` endpoint-function configuration-space defaults.
- Lines 6297-7213: MSI-X table decoder defaults for AMDGFX, PSP, USB3_0, USB3_1, MP2, GBE0, and GBE1, using `smnPCIEMSIX_<IP>_MSIX_TBL_*_DEFAULT`.
- Lines 7214-7241: MSI-X pending-bit-array decoder defaults for those same IPs, using `smnPCIEMSIX_<IP>_MSIX_PBA_*_DEFAULT`.
- Lines 7242-8445: PCIe root-port/link configuration-space defaults for `smnBIFPLR0_*_DEFAULT` through `smnBIFPLR6_*_DEFAULT`.
- Lines 8446-8714: PCIe port/link-control defaults for `smnBIFP0_*_DEFAULT` through the first part of `smnBIFP3_*_DEFAULT`.

Most values are `0x00000000`, but the nonzero defaults encode PCI capability-list links, PCIe device/link capabilities, MSI message-control defaults, AER severity/masks, BAR control defaults, MSI-X vector-control masking, lane equalization defaults, and PCIe link-control tuning values.

## Address Blocks Covered

Address-block comments in this chunk divide the constants into these generated register-map regions:

- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, `epf1`, and `epf2`: endpoint PCI configuration defaults for device 1 functions 0-2. EPF0 has the widest visible surface, including VC, AER, secondary PCIe capability, 16 lane equalization registers, ACS, LTR, and ARI. EPF1 and EPF2 are shorter and omit several of the extended capability groups visible on EPF0.
- `nbio_nbif0_pciemsix_*_MSIXTDEC`: MSI-X table-entry decoder defaults for seven IP blocks. Each table decoder exposes repeated vectors with address low/high, message data, and vector control defaults. Vector-control defaults are mostly `0x00007f7f`, implying masked or reserved default vector-control bytes in packed table registers.
- `nbio_nbif0_pciemsix_*_MSIXPDEC`: compact MSI-X PBA decoder defaults with one low/high pair per IP, all zero in this chunk.
- `nbio_pcie0_bifplr0_cfgdecp` through `bifplr6`: seven repeated PCIe logical root-port configuration-space blocks. Each block includes bridge identity/class fields, bus/window registers, MSI, SSID/MSI-map, PCIe vendor-specific and VC capabilities, device serial number, AER/root error reporting, TLP prefix logs, secondary PCIe capability, per-lane equalization for lanes 0-15, ACS, LTR, DPC, L1 PM substates, and PCIe link margining capability/status/control defaults.
- `nbio_pcie0_bifp0_pciedir_p` through partial `bifp3`: PCIe port-direction/link-layer control defaults for transmit, replay, credits, flow control, error injection, RX, link controller, CDR, lane control, L1 PM substates, HPGI, BCH ECC, and TXCLK performance counter controls. BIFP3 is incomplete at the chunk boundary.

## Control Flow

There is no executable control flow. The effective behavior is compile-time substitution:

1. A consumer includes `nbio_7_0_default.h`.
2. Consumer code references one or more `smn..._DEFAULT` macros by exact generated name.
3. The compiler substitutes the literal reset/default value.
4. Runtime code may use that value for comparison, initialization, reset sequencing, power-management register programming, or hardware-state assumptions.

The header itself does not decide whether defaults are written to hardware; that behavior lives in consumers such as `amdgpu/nbio_v7_0.c`, `amdgpu/soc15.c`, and `pm/powerplay/hwmgr/smu10_inc.h`, which include this file.

## State Represented

The constants describe expected default state for several hardware-visible areas:

- PCI endpoint-function state: vendor/device/class fields, BARs, interrupt pins, MSI/MSI-X descriptors, PCIe capabilities, AER status/mask/severity/logs, ACS/ARI/LTR/DPA capability registers, and optional SATA capability/IDP registers for some functions.
- MSI-X state: per-IP MSI-X table entries, with address/data defaults cleared and vector-control defaults repeated across packed entries; PBA defaults are all zero.
- PCIe root-port state: bridge bus numbering and memory/IO windows, power-management capabilities, root/slot/link/device capabilities, MSI mapping, VC resource controls, error reporting, secondary PCIe lane equalization, L1 PM substates, DPC, and link margining controls/status.
- PCIe physical/link-direction state: TX/RX credits, replay and ACK latency controls, link training and width/speed controls, CDR/equalization coefficients, link-management masks, lane controls, L1 substates, HPGI, BCH ECC, and performance counting.

The file is stateless C text, but these values are part of the driver's model of hardware reset or default configuration state for NBIO 7.0 ASICs.

## Dependencies

Direct dependencies are convention-based:

- Register offsets for the same logical names live in `nbio_7_0_offset.h`; for example, BIFPLR offset macros use `cfgBIFPLR*_0_*` names while this file supplies matching `smnBIFPLR*_*_DEFAULT` values.
- Field-level bit definitions live in `nbio_7_0_sh_mask.h`; default constants here are whole-register values and do not define field masks or shifts.
- SMN address mappings live in `nbio_7_0_smn.h` and other sibling NBIO generated headers.
- Consumers include this header from AMDGPU and power-management code, notably `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- Correct use depends on exact generated names; token-pasted or hand-written macro references will fail at compile time if a `_DEFAULT` macro is renamed, omitted, or moved to a different ASIC-version header.

## Risks

- The chunk boundaries are not semantic. The first visible macro belongs to a DEV0 EPF7 block started before line 5827, and the last visible macro stops midway through BIFP3 link-controller defaults.
- The repeated blocks are highly regular but not perfectly identical. EPF0 has extra capability groups compared with EPF1/EPF2, USB3 contributes two MSI-X table/PBA instances, and BIFP3 is only partial in this chunk.
- Many nonzero values are capability-list pointers or packed bitfields. Changing a value without consulting the matching offset and sh/mask headers can silently corrupt PCIe capability-chain layout, error-reporting behavior, MSI/MSI-X masking, or link-training defaults.
- The BIFPLR0-BIFPLR6 families duplicate long PCIe root-port capability sets. A one-instance edit can create inconsistent behavior across ports unless intentionally ASIC-specific.
- Generated headers are brittle under manual edits. Any update must stay synchronized with `nbio_7_0_offset.h`, `nbio_7_0_sh_mask.h`, hardware register XML/source data, and downstream code that expects NBIO 7.0 names.
- Defaults are not access permissions. Several macros name status, log, error-injection, or captured-state registers whose runtime write/read semantics are determined by hardware and driver accessors outside this file.

## Unresolved Cross-Chunk References

- Previous chunk: owns the start of `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, including identity, BAR, PCIe capability, and MSI defaults before the line-5827 `MSIX_TABLE` tail.
- Next chunk: owns the remainder of `nbio_pcie0_bifp3_pciedir_p`, plus subsequent BIFP port-direction blocks after `smnBIFP3_PCIE_LC_STATE2_DEFAULT`.
- Companion generated headers: the offsets, masks, shifts, and SMN addresses needed to interpret these defaults are outside this chunk in `nbio_7_0_offset.h`, `nbio_7_0_sh_mask.h`, and `nbio_7_0_smn.h`.
- Runtime consumers: this chunk does not show how defaults are used. Inclusion sites in AMDGPU NBIO, SOC15, and SMU10 power-management code determine whether a macro is used for reset programming, comparison, or register-table construction.
