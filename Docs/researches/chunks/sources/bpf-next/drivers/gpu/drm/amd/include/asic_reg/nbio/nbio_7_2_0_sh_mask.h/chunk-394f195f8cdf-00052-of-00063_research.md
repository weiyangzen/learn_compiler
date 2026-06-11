## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO register bitfield header. It defines `_SHIFT` and `_MASK` macros for PCIe/NBIO configuration-space registers, mainly for `BIFPLR5_1` tail fields and a large `BIFPLR6_1` address block labeled `nbio_pcie0_bifplr6_cfgdecp`. There is no executable logic here; the file’s purpose is to provide symbolic bit positions and masks for low-level register reads/writes elsewhere in the AMD DRM driver.

Important symbol patterns:
- `BIFPLR5_1_LANE_[8-15]_MARGINING_LANE_CNTL/STATUS` define lane margining fields: receiver number, margin type, usage model, and payload/status payload.
- `BIFPLR5_1_PCIE_CCIX_*` covers CCIX capability headers, ESM support, ESM control/status, 20GT/25GT per-lane equalization presets, and optimized TLP format controls.
- `BIFPLR6_1_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST, bridge window, interrupt, and capability-pointer registers mirror standard PCI/PCIe config layout.
- `BIFPLR6_1_PCIE_CAP*`, `DEVICE_CAP*`, `DEVICE_CNTL*`, `LINK_CAP*`, `LINK_CNTL*`, `LINK_STATUS*`, `SLOT_*`, and `ROOT_*` define PCIe capability fields for payload sizing, link training, link width/speed, hotplug, power management, CRS/PME, and interrupts.
- Advanced capabilities include AER (`PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_CAP_CNTL`, header/prefix logs), ACS, multicast, L1 PM substates, DPC/RP PIO logging, DLF, 16GT PHY, ESM capability bitmaps, and margining.
- Per-lane arrays are unrolled as separate macros for lanes 0-15, especially equalization and margining controls.

Dependencies and integration role are preprocessor-based. Driver code can combine these masks and shifts with MMIO/config-space access helpers to extract or set register fields. The header depends on consumers knowing the matching register addresses, likely from companion offset headers; this chunk only exposes bit layout, not register offsets or access functions.

Risks:
- The file is mechanically repetitive, so a single copied mask/shift error can silently corrupt hardware programming.
- Many fields are write-sensitive hardware controls: link retrain, equalization, ESM enable/calibration, DPC trigger, ACS, AER masks/severity, and power-management bits.
- Several macros have doubled suffixes such as `...ERR_MASK__DLP_ERR_MASK_MASK`, which is intentional naming from field names but easy to misuse.
- Widths vary between 8/16/32-bit-looking masks despite all being C integer constants with `L`; callers must preserve register width and reserved bits.
- The chunk starts and ends mid-file, so include guards, companion address definitions, and following margining status macros are not visible.

Study notes:
- Treat each macro pair as `field = (reg & MASK) >> SHIFT`; writes should clear `MASK` first, then OR shifted values masked to field width.
- The repeated lane blocks are best understood as generated register metadata rather than hand-maintained API surface.
- For compiler/frontend study, this file is a stress case for preprocessing scale, macro-token handling, integer literal parsing, and symbol-table volume rather than semantic C control flow.
