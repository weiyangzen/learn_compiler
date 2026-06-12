# Chunk Research: chunk_ae2bcfac1b3c_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 4879-7381

## Scope

This chunk is a generated-style slice of the AMD NBIO 7.7.0 register offset header. It is C preprocessor data only: no functions, structs, enums, globals, conditionals, inline helpers, or executable statements appear in the requested range.

The range contains 2,395 `#define` lines: 1,197 register offset macros and 1,198 `_BASE_IDX` macros. The one-extra base-index count is caused by the lower chunk boundary: line 4879 is `regBIF_CFG_DEV2_RC0_SLOT_STATUS2_BASE_IDX`, while the matching `regBIF_CFG_DEV2_RC0_SLOT_STATUS2` offset is line 4878, just before this chunk. Every visible `_BASE_IDX` value is `5`.

The visible offsets span PCIe configuration-space definitions, NBIF/RCC register blocks, BIF miscellaneous/reset/RAS/SION blocks, and the beginning of the DEV0 EPF0 endpoint-function PCIe configuration map. Values visible in this chunk range from `0x0828` through `0x100bc` for non-base offset definitions, with additional lower-address reset/RAS/misc blocks interleaved according to generated address-block order.

## APIs And Data Defined

The public API surface is a large macro namespace consumed by AMDGPU/NBIO register access code:

- `reg...` macros define register offsets within an ASIC register address block.
- Matching `reg..._BASE_IDX` macros define the SOC15 register base index, uniformly `5` in this chunk.
- Macro names encode hardware block, device/function identity, PCIe role, and register purpose, for example `regBIF_CFG_DEV2_RC0_PCIE_LINK_CNTL3`, `regRCC_EP_DEV1_EP_PCIE_SCRATCH`, `regBIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1`, and `regBIF_CFG_DEV0_EPF0_0_PCIE_PASID_CNTL`.

Visible PCIe config-space and capability offsets include:

- DEV2 root-complex continuation from `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` at base address `0x10102000`, starting with the base index for `SLOT_STATUS2` and continuing through MSI, SSID, MSI map, vendor-specific enhanced capability, virtual channels, device serial number, Advanced Error Reporting, secondary PCIe, equalization lanes 0-15, ACS, Data Link Feature, 16 GT/s PHY, lane margining, and Reset Time Reporting registers.
- DEV0 EPF0 endpoint-function start from `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` at base address `0x10140000`, covering standard PCI header offsets, BARs, capability pointers, vendor capability, power management, PCIe capability, MSI/MSI-X, vendor-specific and virtual-channel enhanced capabilities, device serial number, AER logs, Resizable BARs, power budgeting, DPA, secondary PCIe, lane equalization, ACS, ATS, Page Request Interface, PASID, and the start of multicast capability metadata through `PCIE_MC_ENH_CAP_LIST`.

Visible NBIF/RCC/BIF register-block offsets include:

- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC` and `nbio_nbif0_bif_bx_SYSDEC` at base `0x10120000`, defining PF1 MM/index/data, PCIE index/data, indirect index/data, BME status, mailbox/interrupt/remap, clock request, BACO, strap, VF, BIOS, GFX, and NBIF strap/config offsets.
- `nbio_nbif0_rcc_strap_BIFDEC1:1` at base `0x10120000`, defining RCC BIF strap, device/port strap, EPF strap, and per-device strap families.
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1`, `rcc_dwn_dev0_BIFDEC1`, `rcc_dwnp_dev0_BIFDEC1`, and `rcc_dev0_BIFDEC1` at base `0x10120000`, defining endpoint scratch, hotplug/message-number, lane/equalization, DPA, downstream, error, and IOV-related offsets for DEV0_1.
- `nbio_nbif0_bif_bx_BIFDEC1` and `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, defining BIF block strap and PF/VF-visible BME or status offsets.
- `nbio_nbif0_rcc_strap_rcc_strap_internal` at base `0x10100000`, defining DEV0/DEV1/DEV2 port strap and EPF strap ranges.
- RCC port decoder groups for DEV0, DEV1, and DEV2 at bases `0x10131000`, `0x10131200`, and `0x10131400`, each with device support, endpoint scratch/DPA, downstream reserved, downstream-port error, and related offsets.
- `nbio_nbif0_bif_misc_bif_misc_regblk` at base `0x10100000`, defining miscellaneous scratch, interrupt line, outstanding VC allocation, BIFC DMA/SDP/PASID/performance/clock/power/atomic/error-log, NBIF strap/power/interrupt, SMN, self-ring, HRP/GMI credits, disconnect hysteresis, BDF control, and early-wakeup offsets.
- `nbio_nbif0_bif_rst_bif_rst_regblk` at base `0x10100000`, defining hard/software reset, VPU reset, per-PF FLR and D3hot-to-D0 reset controls for DEV0/DEV1/DEV2, reset/FLR/D3hot/power interrupt status and masks, and per-function D-state value offsets.
- `nbio_nbif0_bif_ras_bif_ras_regblk` at base `0x10100000`, defining BIFL RAS central, leaf, IOHUB interrupt, and virtual-wire status/control offsets.
- `nbio_nbif0_nbif_sion_SIONDEC` at base `0x10100000`, defining SION client 0-2 response/request pool-credit and burst-target offsets plus SION control registers.

## Control Flow

There is no runtime control flow in this chunk. The apparent ordering is generated hardware-map order:

1. Continue a DEV2 root-complex PCIe config-space block that began before this range.
2. Emit NBIF BIF/BX, RCC strap, RCC endpoint/downstream/downstream-port, miscellaneous, reset, RAS, and SION address-block groups.
3. Start the DEV0 EPF0 endpoint-function PCIe config-space block and proceed through standard PCI header and PCIe enhanced capability offsets.

Runtime sequencing is imposed by consumers that include this header and pass the macros to AMDGPU register access helpers. This file itself does not choose when registers are read, written, polled, masked, or sequenced.

## State And Data Effects

This chunk has no direct state effects. It does not access hardware, allocate memory, mutate driver objects, perform I/O, acquire locks, or define storage.

The constants indirectly describe registers that can affect NBIO/PCIe state when used by other code. Visible control/status domains include MSI/MSI-X routing, PCIe virtual channels, AER status and masks, lane equalization, 16 GT/s link training support, lane margining, reset-time reporting, dynamic power allocation, RCC hotplug/downstream-port state, PF/VF FLR and D3hot reset controls, power/D-state interrupts, BIFC DMA/PASID/SDP/SMN behavior, RAS reporting, SION credit programming, ATS/PRI/PASID, and early endpoint BAR/capability setup.

Many offsets alias intentionally because PCI/PCIe config registers pack multiple logical fields into the same dword. Examples visible here include command/status pairs, MSI data/address variants, virtual-channel control/status, lane equalization pairs, DPA substate allocation groups, ACS/ATS/PASID control and capability pairs, and DEV0 EPF0 standard PCI header fields.

## Dependencies

- This header depends on the AMD-generated ASIC register database for NBIO 7.7.0. The source metadata is outside this chunk, so silicon-level correctness cannot be proven from the header alone.
- Consumers need matching field shift/mask headers, typically `nbio_7_7_0_sh_mask.h`, to manipulate individual fields in the registers whose offsets are defined here.
- AMDGPU SOC15/NBIO helper code depends on the exact `reg...` and `reg..._BASE_IDX` token spelling. Register helper macros commonly token-paste or pair an offset macro with its base-index macro.
- The surrounding include guard and license are outside this chunk but apply file-wide.
- Hardware semantics for read-only, write-one-to-clear, sticky, reset-sensitive, and side-effect registers are not encoded in this offset header. Callers must rely on hardware documentation and driver sequencing.

## Risks And Invariants

- The central invariant is one offset macro paired with one `_BASE_IDX` macro for every complete register definition. This chunk has one boundary exception at line 4879, where the base-index macro belongs to an offset at line 4878.
- Every visible base index is `5`. Any accidental drift in a base-index macro could direct reads or writes to the wrong SOC15 address space even if the offset number is correct.
- Repeated DEV/RCC/EPF/PF/VF names are easy to transpose. A generator or manual edit that swaps DEV0/DEV1/DEV2, EPF0/EPF1, PF indices, or `RC0` versus endpoint names can compile but target the wrong PCIe function or hardware block.
- Packed-register aliases are expected, not necessarily duplicate bugs. Validation must distinguish intentional shared dword offsets from accidental duplicate names or wrong offsets.
- Reset, FLR, D3hot-to-D0, power, and interrupt mask/status offsets are sensitive because consumers can affect device availability, interrupt delivery, and recovery behavior.
- PCIe link, equalization, lane margining, AER, ATS/PRI/PASID, virtual-channel, and BAR-related offsets are high-risk integration points; incorrect constants can cause link training failures, bad diagnostics, broken virtualization/IOMMU behavior, or malformed endpoint configuration.
- This macro-only header cannot express access width, ordering requirements, clear-on-read behavior, privilege restrictions, or register volatility. Those rules must come from consumers and hardware specs.

## Unresolved Cross-Chunk References

- The `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` address-block comment and early DEV2 RC0 offsets are before this chunk. The visible range starts at the `_BASE_IDX` for `regBIF_CFG_DEV2_RC0_SLOT_STATUS2`, whose offset macro is line 4878.
- The previous chunk is needed for the complete DEV2 RC0 PCIe base capability sequence, including device/link/slot capability 2 registers that immediately precede the visible MSI block.
- The DEV0 EPF0 endpoint-function block continues after line 7381. The next visible lines define `PCIE_MC_CAP`, `PCIE_MC_CNTL`, multicast address/receive/block registers, LTR, ARI, SR-IOV, DLF, 16 GT/s PHY, lane margining, VF Resizable BAR, and Reset Time Reporting offsets.
- Matching field shift/mask definitions, register access call sites, and actual runtime programming flows are outside this chunk.
- Later chunks are needed to confirm whether every DEV0 EPF0 offset begun here has its expected `_BASE_IDX` pair through the end of the endpoint capability map.
