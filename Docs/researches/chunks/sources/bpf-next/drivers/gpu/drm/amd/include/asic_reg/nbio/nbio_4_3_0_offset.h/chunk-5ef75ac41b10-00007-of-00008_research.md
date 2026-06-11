## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`

This chunk is a generated-style AMD NBIO 4.3.0 register offset header. It contains only C preprocessor constants: MMIO register offsets named `reg...` plus PCI configuration-space offsets named `cfg...`. There are no functions, types, control flow, or runtime logic visible.

Purpose: provide symbolic offsets for AMDGPU/DRM code that programs NBIO, NBIF, GDC, PCIe, reset, RAS, SR-IOV, MSI/MSI-X, BAR, lane equalization, link-speed, and error-reporting registers.

Important visible register groups:

- `regGDC1_*`: GDC/NGDC controls, reserved registers, doorbell status, ATDMA/S2A misc control, early wakeup, and power-gating controls. These use `_BASE_IDX 3`.
- `regGDCSOC_*`: GDC RAS/error response block, including central status, leaf control/status registers, and misc controls. Address block comments show base address `0x1400000`.
- `regSHUB_*`: reset controls such as PF FLR reset, VPU reset, link reset, hard/soft reset, SDP port reset, and reset misc trailer.
- `regHST_CLK0_SW*_CL0_CNTL`: small syshub direct clock-control block.
- `cfgPSWUSCFG0_1_*`: PCIe upstream/config bridge-style config space, including standard PCI header fields, PM, PCIe capability, MSI, vendor-specific capabilities, AER, VC, ACS, MC, LTR, ARI, DLF, 16GT/32GT link capability, and margining registers.
- `cfgBIF_CFG_DEV0_RC1_*`: root-complex style PCI config offsets with slot capability/status, AER, lane equalization, ACS, DLF, 16GT/32GT support, and margining.
- `cfgBIF_CFG_DEV0_EPF0_1_*`: endpoint function 0 config offsets, including six BARs, MSI/MSI-X, AER, BAR enhanced capability, power budget, DPA, PASID, multicast, LTR, ARI, SR-IOV, VF resize BAR, and 32GT link registers.
- `cfgBIF_CFG_DEV0_EPF0_VF0_1` through `VF15_1`: repeated virtual-function config-space maps. These expose standard config header offsets, PCIe capability, MSI/MSI-X, vendor-specific capability, AER, and ARI, but not the full PF capability set.
- `cfgBIF_CFG_DEV0_EPF1_1`, `EPF2_1`, `EPF3_1`: additional endpoint functions. EPF1/EPF2 include richer capability maps; EPF3 is cut off mid-symbol in this chunk.

Dependencies and integration role: this header is meant to be included by AMDGPU ASIC-specific code and register access helpers. The `_BASE_IDX` macros likely select a register aperture/base table entry, while the numeric values are offsets passed to low-level MMIO or config-space read/write macros. The file depends on consumers knowing register width, access semantics, bit fields, and whether an offset is MMIO or PCI config space; none of that is defined in this chunk.

Risks and gotchas:

- Several symbols intentionally alias the same offset, especially MSI layouts, e.g. `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` at `0x00a8`, or `MSI_MASK_64` and `MSI_PENDING` at `0x00b0`. Consumers must choose the name matching the active MSI mode/layout.
- Config offsets are byte offsets, not all 32-bit register indices. Some lane and substate entries advance by one or two bytes.
- MMIO `reg...` entries and PCI config `cfg...` entries use different addressing domains; mixing them would be a serious hardware programming bug.
- This chunk starts and ends in the middle of the file, so include guards, generation metadata, preceding definitions, and the completed `EPF3` block are not visible.
- The repeated VF blocks are highly mechanical; edits should be generated or carefully diffed, not hand-maintained.

Study notes: treat this as ABI-like hardware interface data. The names encode block, device/function/VF identity, capability, and register role. For compiler or binary-tooling study, the key point is that these macros disappear after preprocessing and become immediate constants in register access code, so tracing actual hardware accesses requires following macro expansion in consuming C files.
