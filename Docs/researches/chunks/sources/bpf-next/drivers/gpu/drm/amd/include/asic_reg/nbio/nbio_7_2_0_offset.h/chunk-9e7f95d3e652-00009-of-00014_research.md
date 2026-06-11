## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

Partial generated AMD NBIO 7.2.0 register-offset header. This chunk is entirely C preprocessor `#define` data: symbolic register names mapped to numeric offsets plus matching `_BASE_IDX` macros, almost all with base index `5`. No functions, structs, enums, bitfield masks, or executable logic are visible.

Purpose: provide stable symbolic names for AMDGPU/NBIO low-level register access code. Visible blocks cover trap request/response registers, 16 trap comparators, SB bridge-style registers, MCA SMN interrupt registers, RAS/parity/error-action registers, NBIF/BIF indirect MMIO and PCIe registers, RCC strap/device/endpoint/downstream registers, GDC doorbell/power/DPM controls, MSI-X vector table/PBA registers, and PCIe root-port config-space mirrors for `BIFPLR0_1` and `BIFPLR1_1`.

Important visible patterns:
- `regTRAP_*` and `regTRAP0_*` through `regTRAP15_*`: trap status, request/response payload registers, and address/command/mask controls.
- `regPARITY_*`, `regRAS_*`, `reg*ACTION_CONTROL`, `regSYNCFLOOD_STATUS`, `regNMI_STATUS`, `regPOISON_*`, `regAPML_*`: RAS/error reporting and error-action configuration.
- `regBIF_BX2_*`, `regBIF_BX_PF2_*`: BIF/NBIF MMIO index/data, BIOS scratch, CAM remap, interrupts, doorbells, HDP coherency flush/invalidate, GPUIOV, mailbox, ring buffer, VF controls, and pad controls.
- `regRCC_*`: RCC straps, PCIe endpoint/downstream controls, DPA power allocation aliases, GPUIOV/host VM, bus numbering, peer framebuffer offsets, and link controls.
- `regGDC1_*`: GDC/SHUB controls, doorbell ranges for SDMA/IH/VCN/RLC, ATDMA, power gating, and SHUBCLK DPM counters/weights.
- `regRCC_DEV0_EPF0_1_GFXMSIX_*`: MSI-X vector address/data/control definitions and pending bit array aliases.
- `regBIFPLR0_1_*` and `regBIFPLR1_1_*`: PCIe config/capability register map, including standard PCI header fields, MSI, vendor-specific caps, VC, serial number, AER, ACS, multicast, L1 PM substates, DPC, ESM, data link feature, 16GT PHY, lane equalization, lane margining, and CCIX-related entries.

Dependencies are implicit: consumers must use the AMDGPU register access conventions that pair `regFOO` with `regFOO_BASE_IDX`. The chunk itself has no includes or guards visible, and provides offsets only; field interpretation must come from corresponding mask/shift headers or hardware documentation not present here.

Integration role: this header is ABI/binary-tooling relevant because the numeric constants encode hardware register addresses. Any change can redirect MMIO/config-space reads or writes. Several symbols intentionally share the same address, likely representing fields packed into one register or generated aliases, for example PCI config header fields, MSI data variants, DPA substate allocations, MSI-X aliases, and lane equalization groups.

Risks:
- Some offsets are very large, e.g. `0x3fff7bfc2400`, so consumers must use types wide enough for these constants.
- Repeated addresses are normal in this style but dangerous for naive tooling that assumes one symbol per offset.
- This chunk begins mid-file and ends mid-definition, so include guards, earlier base blocks, and the final `regBIFPLR1_1_LANE_2_MARGINING_LANE_STATUS` line are not visible.
- Hand-editing generated offset tables risks desynchronizing from hardware specs and companion bitfield headers.

Study notes: treat names as structured hardware paths. Prefixes identify subsystem and instance (`TRAP`, `RAS`, `BIF_BX2`, `RCC_DEV0`, `GDC1`, `BIFPLR0/1`), while suffixes identify register purpose. For analysis scripts, preserve duplicate-name-to-address relationships, parse `_BASE_IDX` separately, and keep address block comments because they provide the only visible grouping metadata in this chunk.
