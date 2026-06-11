# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_0_smn.h

Source group: `group-001511-f20edb0f4539`
Grouped report: `Docs/researches/groups/group-001511-f20edb0f4539_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_0_smn.h`

Purpose: static register map header for AMD NBIO 7.4.0 SMN-addressable registers. It provides preprocessor constants only; no logic, types, or inline helpers. The file groups addresses by hardware block comments, so its main role is hardware/firmware-facing address definition for low-level DRM/AMD code.

Important symbols/configuration:
- `smnBIFL_RAS_CENTRAL_STATUS`: BIF RAS status register in the `nbio_nbif0_bif_ras_bif_ras_regblk` block.
- `smnNBIF_MGCG_CTRL_LCLK`: NBIF clock-gating control.
- `smnCPM_CONTROL`, `smnPCIE_CNTL2`, `smnPCIE_CI_CNTL`: PCIe/NBIO control-plane registers.
- `smnPCIE_PERF_*`: a dense set of PCIe performance counter control/count registers, split across `TXCLK1-4`, `SCLK1-2`, plus event port-select controls.
- `smnPCIE_RX_NUM_NAK`, `smnPCIE_RX_NUM_NAK_GENERATED`: PCIe NAK accounting counters.
- `smnIOHC_INTERRUPT_EOI`: interrupt end-of-interrupt register in an IOHC misc block.
- `smnRAS_GLOBAL_STATUS_LO`, `smnRAS_GLOBAL_STATUS_HI`: global RAS status low/high registers.

Dependencies:
- Depends only on the C preprocessor and include guards.
- Intended to be consumed by AMD GPU driver code that performs MMIO/SMN register access; that access machinery is not shown here.
- Comments encode block/base-address provenance, which downstream users likely rely on for correlating generated register headers with hardware docs.

Integration role:
- Acts as a chip-version-specific ABI layer between driver code and NBIO 7.4.0 hardware.
- Supports multiple driver concerns visible from symbol names: RAS status reporting, PCIe control, performance monitoring, interrupt acknowledgement, and power/clock gating control.

Risks:
- Pure numeric macros are easy to misuse across ASIC generations; using this header with the wrong IP version would silently target wrong addresses.
- No typing or namespace isolation beyond macro names, so collisions or accidental arithmetic misuse are possible.
- Address comments are informative only; there is no compile-time validation that a symbol stays within the documented block/base range.

Study notes:
- Treat this as generated-or-curated hardware metadata rather than handwritten behavior.
- The naming pattern is meaningful: `smn` prefix implies SMN address space, while suffixes like `_CNTL`, `_COUNT0`, `_STATUS`, `_EOI` indicate expected register roles.
- The grouped `PCIE_PERF_*` definitions suggest paired counter channels and separate clock domains, which is useful when tracing performance-monitor setup code elsewhere.
