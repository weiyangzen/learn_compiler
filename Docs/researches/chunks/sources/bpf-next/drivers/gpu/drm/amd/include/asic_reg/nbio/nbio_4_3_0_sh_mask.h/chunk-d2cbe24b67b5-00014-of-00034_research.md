## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`

Partial AMD GPU NBIO/PCIe register field header. This chunk is macro-only hardware ABI data: each register block defines `__SHIFT` and `__MASK` constants for bitfield extraction/update in 32-bit MMIO/SMN registers. It contains no functions, types, includes, or executable logic in the visible portion.

Important symbol groups:
- PCIe link-control fields: `PCIE_LC_CNTL7` through `PCIE_LC_CNTL12`, `PCIE_LC_SPEED_CNTL2`, force coefficient/equalization registers for 16GT and 32GT.
- PCIe strap/config capability fields: `PCIEP_STRAP_LC`, `PCIEP_STRAP_LC2`, `PCIE_STRAP_F0`, `PCIE_STRAP_MISC`, `PCIE_STRAP_MISC2`, `PCIE_STRAP_PI`, `PCIE_STRAP_I2C_BD`.
- Power-management/L1 substates: `PCIE_LC_L1_PM_SUBSTATE*`, `CPM_CONTROL`, `CPM_CONTROL_EXT`, `LC_CPM_CONTROL_0/1`, `PCIE_LC_PM_CNTL*`.
- TX/RX datapath and flow-control: `PCIE_TX_SEQ`, `PCIE_TX_REPLAY`, credit advertise/init/status registers, `PCIE_FC_*`, `PCIE_RX_*`, last-TLP capture registers.
- Reset controls: `SWRST_COMMAND_STATUS`, `SWRST_GENERAL_CONTROL`, `SWRST_COMMAND_*`, `SWRST_CONTROL_*`, endpoint reset registers.
- Diagnostics/perf/test: `PCIE_PERF_*`, `PCIE_PRBS_*`, `PCIE_LC_STATE*`, `PCIE_LC_STATUS*`, `PCIE_P_*`.
- Address/aperture and fenced registers: `SMN_APERTURE_ID_*`, `PCIE_HIP_REG*`, `SMU_PCIE_FENCED*`.

Dependencies are implicit: consumers need matching register address definitions from companion ASIC register headers and AMDGPU register access helpers. These macros are intended to be combined with read/modify/write operations, usually by masking and shifting register values.

Integration role: this file is part of the AMD DRM driver's generated ASIC register description for NBIO 4.3.0. It preserves the bit-level contract between driver code and hardware, so correctness matters for PCIe training, link speed changes, ASPM/L1 substates, resets, power gating, error handling, and performance counters.

Risks:
- The chunk begins mid-file and even starts with a truncated-looking symbol line lacking `#define`, so this view should not be treated as syntactically complete.
- Macro names are hardware ABI; changing values or names can silently break register programming.
- Many fields are adjacent or overlapping by design; callers must use the paired mask/shift for the exact register field.
- Some fields control reset, training, clock gating, and link power states; wrong writes could cause link instability or device loss.

Study notes:
- Pattern is consistent: `REGISTER__FIELD__SHIFT` gives bit offset, `REGISTER__FIELD_MASK` gives the field mask.
- Multi-bit fields are common, for example link width, latency values, credit counts, reset enable maps, and per-port gate masks.
- Full-width masks like `0xFFFFFFFFL` indicate whole-register payload/status values.
- This chunk is best read as generated hardware metadata, not hand-authored policy logic.
