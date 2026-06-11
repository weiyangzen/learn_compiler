## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for NBIO 4.3.0 PCIe/BIF configuration space. It defines `__SHIFT` and `__MASK` macros for fields in virtual-function PCI config blocks, mainly `BIF_CFG_DEV0_EPF0_VF10_0`, `VF11_0`, `VF12_0`, and the beginning of `VF13_0`. The visible content is macro data only: no functions, types, includes, or executable logic.

Important symbol pattern: each register field is named as:

`BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT`  
`BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>_MASK`

The visible register groups cover standard PCI/PCIe configuration and extended capability areas: vendor/device IDs, command/status, revision/class/header/BIST, BARs, subsystem IDs, ROM BAR, capability pointers, PCIe capability/control/status, PCIe 2.0 device/link capability/control/status, MSI/MSI-X capability state, vendor-specific extended capability headers, Advanced Error Reporting, ARI, and RTR timing data.

Dependencies are implicit: driver code using this header must pair these field masks with matching register address definitions from another generated ASIC register header. The macros are intended for bit extraction and register composition, likely through AMDGPU helper macros that apply mask/shift operations. This file itself does not define those helpers.

Integration role: it provides ABI-like hardware register layout constants for AMDGPU NBIO/BIF programming. The repetition across `VF10`, `VF11`, `VF12`, and `VF13` suggests SR-IOV virtual-function PCI config-space decoding, where each VF exposes equivalent PCIe capability layouts with separately named register blocks.

Notable visible configuration areas:

- PCI command/status fields include IO/memory access, bus mastering, SERR, interrupt disable, capability-list status, target/master aborts, and parity errors.
- PCIe device/link controls include error reporting enables, relaxed ordering, max payload/read request size, FLR initiation, link retrain/disable, common clock, ASPM-like PM control, and bandwidth interrupt controls.
- Device/link capability 2 fields include completion timeout support, ARI forwarding, AtomicOps, LTR, OBFF, 10-bit tags, TLP prefix support, emergency power reduction, FRS, supported link speeds, crosslink, SKP OS support, and DRS.
- MSI/MSI-X fields define capability-list IDs, message control, address/data/mask/pending registers, MSI-X table/PBA BIR and offsets.
- AER fields expose uncorrectable/correctable error status, masks, severity, header logs, TLP prefix logs, and ECRC/multi-header control bits.
- ARI fields define capability/control bits for function groups and next-function number.
- RTR data fields expose reset, data-link-up, FLR, and D3hot-to-D0 timing fields plus a validity bit.

Risks: these constants are hardware-contract data, so off-by-one shifts or wrong masks would silently corrupt PCIe config behavior. The repeated VF blocks are mechanically similar, which makes copy/paste or generator errors hard to notice in review. Some macro names contain doubled semantic suffixes such as `__DLP_ERR_MASK_MASK`, because the field itself is named `*_MASK`; users must distinguish the hardware field name from the generated macro suffix.

Study notes: treat this as generated register metadata, not hand-authored logic. When reading users, look for paired address macros and helper calls that combine `FIELD_MASK` and `FIELD__SHIFT`. Verify whether code accesses the correct VF-numbered block, since the visible sections are structurally identical but represent different virtual functions. The chunk begins and ends mid-file, so conclusions should be limited to the visible VF10-VF13 portions.
