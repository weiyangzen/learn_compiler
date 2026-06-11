## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

This chunk is a generated-style AMDGPU NBIO 7.7.0 register offset header. It defines preprocessor constants mapping PCIe/NBIO configuration-space register names to MMIO/register offsets, plus a matching `_BASE_IDX` macro for each register. The visible section is entirely macro data; there are no functions, structs, includes, conditionals, or executable logic.

Important symbols are grouped by commented `addressBlock` and `base address`. Visible groups include `nbio_pcie0_bifplr1_cfgdecp` through `nbio_pcie0_bifplr4_cfgdecp`, several reduced `nbio_pcie1_bifplr*_cfgdecp` groups, `nbio_pcie1_bifplr5_cfgdecp`, and the start of `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`. Macro families include standard PCI/PCIe config registers such as `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, bus/window registers, MSI, SSID, PCIe capabilities, AER logs, ACS, DPC, ESM, L1 PM substates, and 16GT/32GT link capability/control/status registers. Many logical fields share the same offset, reflecting multiple fields packed into one DWORD, e.g. `DEVICE_CNTL` and `DEVICE_STATUS`, `LINK_CNTL` and `LINK_STATUS`, or lane-pair equalization controls.

All visible `_BASE_IDX` values are `5`, so consumers likely combine the offset macro with AMDGPU register access helpers that require a register base index. The actual accessors and bitfield definitions are not visible in this chunk.

The integration role is low-level hardware ABI support for the AMD DRM driver: other driver code can refer to stable symbolic names instead of hard-coded offsets when programming NBIO PCIe root ports and related bridge/config blocks. The repeated `BIFPLR{n}_{m}` naming distinguishes multiple PCIe bridge/root-port instances and NBIO/PCIe block instances.

Risks are typical for generated hardware headers: a wrong offset or suffix silently targets the wrong hardware register, and shared-offset aliases can be misused if callers assume separate storage. The chunk also starts and ends mid-file, so nearby guards, generation metadata, includes, and adjacent address blocks are not visible. The final visible macro `regBIF_CFG_DEV0_RC1_PCIE_VENDOR_SPECIFIC1_BASE_IDX` is truncated in the prompt, so its value cannot be confirmed from this chunk.

Study notes: treat this as authoritative register-map data, not hand-written logic. When reading call sites, focus on how `reg...` and `reg..._BASE_IDX` are passed into AMDGPU MMIO/register accessor macros, and look for companion headers that define bit masks/shifts for these offsets.
