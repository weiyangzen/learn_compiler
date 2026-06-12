# Chunk Research: chunk_7f8f2270b931_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`  
Line range: 4913-7348

## Scope

This chunk is a generated-style AMD NBIO 7.11.0 register offset header segment. It contains only C preprocessor constants: no functions, structs, enums, inline helpers, includes, or executable statements. The requested range defines 2,400 macros: 1,200 register-offset macros and 1,200 matching `_BASE_IDX` macros. Every `_BASE_IDX` value visible in this chunk is `5`, tying these offsets to the same generated register base-index namespace used by the rest of this header.

The chunk starts in the tail of the `BIF_CFG_DEV1_EPF1_0` PCIe resizable BAR/router capability block, then covers `DEV2` PCIe configuration space for root complex function `RC0` and endpoint functions `EPF0` through `EPF6`, and ends just after the `RCC_EP_DEV0_0` register block begins. Address block comments visible in this range identify:

- `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, base address `0x10102000`, beginning at line 4938.
- `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, base address `0x10150000`, beginning at line 5318.
- `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`, base address `0x10151000`, beginning at line 5764.
- `nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp`, base address `0x10152000`, beginning at line 6024.
- `nbio_nbif0_bif_cfg_dev2_epf3_bifcfgdecp`, base address `0x10153000`, beginning at line 6278.
- `nbio_nbif0_bif_cfg_dev2_epf4_bifcfgdecp`, base address `0x10154000`, beginning at line 6538.
- `nbio_nbif0_bif_cfg_dev2_epf5_bifcfgdecp`, base address `0x10155000`, beginning at line 6798.
- `nbio_nbif0_bif_cfg_dev2_epf6_bifcfgdecp`, base address `0x10156000`, beginning at line 7052.
- `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC`, base address `0x10131000`, beginning at line 7306.

## APIs And Exports

The exported API is the macro namespace consumed by AMDGPU/NBIO driver code and companion generated headers. The macro pattern is:

- `reg<block/register_name>` for a register offset.
- `reg<block/register_name>_BASE_IDX` for the base-index selector associated with that offset.

Representative exported register families in this chunk include:

- Tail of `regBIF_CFG_DEV1_EPF1_0_PCIE_VF_RESIZE_BAR*_CAP/CNTL`, `PCIE_RTR_ENH_CAP_LIST`, and `RTR_DATA*`.
- `regBIF_CFG_DEV2_RC0_*` bridge/root-complex configuration offsets, including standard PCI config IDs, command/status, class-code fields, bridge window fields, PCIe capability registers, MSI, SSID, MSI mapping, vendor-specific capability, virtual channel capability, device serial number, Advanced Error Reporting, root error reporting, secondary PCIe capability, lane equalization, data-link feature, 16 GT/s PHY capability, margining, ACS, and router data registers.
- `regBIF_CFG_DEV2_EPF0_0_*` endpoint-function offsets. EPF0 is the largest endpoint block in this chunk and includes standard endpoint configuration, BAR1-BAR6, adapter/ROM/capability pointers, MSI/MSI-X, vendor and SATA capabilities, PCIe capability, error reporting, secondary/link-training features, margining, ACS, PASID, ARI, power budget, DPA, resizable BAR, and router data offsets.
- `regBIF_CFG_DEV2_EPF1_0_*` through `regBIF_CFG_DEV2_EPF6_0_*` endpoint-function offsets. These repeat the common endpoint layout, but with smaller per-function coverage than EPF0 and with function-specific offset bases from `0x14400` through `0x15800`.
- Beginning of `regRCC_EP_DEV0_0_*` RCC endpoint control offsets, including PCIe scratch/control, interrupt control/status, RX/bus/config control, TX LTR control, DPA capability/control/substate allocation, PME control, and a trailing reserved register.

Within this range, non-`_BASE_IDX` macro counts by visible block are: 11 tail macros for `DEV1_EPF1`, 188 for `DEV2_RC0`, 221 for `DEV2_EPF0`, 128 for each of `DEV2_EPF1`, `DEV2_EPF3`, and `DEV2_EPF4`, 125 for each of `DEV2_EPF2`, `DEV2_EPF5`, and `DEV2_EPF6`, and 21 for the start of `RCC_EP_DEV0`.

## Control Flow

There is no runtime control flow in this header chunk. The effective flow is lexical and generated:

1. Complete the prior chunk's `DEV1_EPF1` resizable BAR and router capability register list.
2. Define `DEV2_RC0` root-complex/bridge PCIe configuration-space offsets.
3. Define `DEV2_EPF0` endpoint-function PCIe configuration-space offsets.
4. Repeat similar endpoint-function register layouts for `DEV2_EPF1` through `DEV2_EPF6`, with per-function offset ranges spaced by `0x400`.
5. Enter the RCC endpoint device-0 register block and define the first PCIe/RCC control and DPA registers before the chunk ends.

Consumers provide all actual control flow by including this header, selecting a register macro, applying the relevant base index, and performing register reads/writes through AMDGPU MMIO, indirect config-space, or generated register-access helpers. This chunk does not reveal those call sites.

## State Model

The state represented here is hardware configuration/register state, not C storage. Major state categories visible in the macro names are:

- PCI configuration identity and command state: vendor/device IDs, command/status, revision, class code, cache-line, latency, header, BIST, adapter IDs, capability pointers, interrupt line/pin, and legacy grant/latency fields.
- BAR and aperture state: root-complex bridge windows, endpoint BAR1-BAR6 offsets, resizable BAR capability/control offsets, ROM base address, and function-specific BAR aperture metadata.
- PCIe link and capability state: core PCIe capability registers, link/device/slot/root capability and control/status registers, secondary PCIe capability, data-link feature capability/status, 16 GT/s link/PHY capability and status, per-lane equalization controls, and lane margining controls/status.
- Interrupt state: MSI and MSI-X capability, message address/data, mask and pending vectors, and root error interrupt/status registers.
- Error-reporting state: Advanced Error Reporting capability list, uncorrectable/correctable error status/mask/severity, AER control, header logs, TLP prefix logs, root error command/status, and error source IDs.
- Virtualization/isolation capability state: ACS, PASID, and ARI capability/control offsets across endpoint functions, plus MSI mapping and vendor-specific capability offsets.
- Power-management state: PMI capability/status/control, power budget data/select/capability, DPA capability/latency/status/control, and DPA substate power allocation registers.
- SATA/vendor-extension state: SATA capability and indirect data/index registers, plus vendor-specific PCIe enhanced capability registers.
- RCC endpoint state: PCIe scratch/control, interrupt state, bus/config/RX/TX LTR controls, function-0 DPA state, PME control, and a reserved RCC PCIe register.

Many macros intentionally share the same numeric offset where multiple logical fields live in one dword. Examples visible here include `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, MSI address/data aliases, DPA status/control aliases, ACS/PASID/ARI capability/control aliases, and per-lane control/status aliases. The paired names describe logical subfields, while the offset constant is the same register address.

## Dependencies

This chunk has no direct include dependency and introduces no declarations beyond macros. Its dependencies are semantic and generated-data oriented:

- It depends on the NBIO 7.11.0 ASIC register specification for exact offsets, function numbering, and address block bases.
- It depends on companion generated NBIO headers that define register masks, shifts, and possibly access helpers for the same register names.
- It depends on AMDGPU/NBIO register access code understanding the base-index value `5` and combining it with the offset constants correctly.
- It depends on PCI/PCIe architectural semantics for config-space layout, capability lists, extended capabilities, AER, ACS, PASID, ARI, MSI/MSI-X, DPA, power budget, lane equalization, and margining.
- It implicitly depends on surrounding chunks for the include guard, file-level comments/license, earlier address blocks, and the remainder of the RCC block.

## Risks

- Manual edits are high risk. A wrong offset or `_BASE_IDX` can direct a read/write to the wrong NBIO register or PCIe function, which may break enumeration, interrupts, power management, error handling, or GPU virtualization behavior.
- The repeated endpoint-function layout is vulnerable to copy/paste drift. EPF1-EPF6 mostly repeat the same register families with offset bases stepped by `0x400`, while EPF0 has a larger set; validation should distinguish intentional per-function differences from generated-data mistakes.
- Shared offsets with different logical names are expected for packed PCI config dwords, but they make naive duplicate-offset checks noisy. Review tooling must account for logical aliases such as `COMMAND`/`STATUS`, capability/control pairs, and lane control/status pairs.
- Several register groups affect advanced PCIe behavior: AER, ACS, PASID, ARI, resizable BAR, MSI/MSI-X, DPA, lane margining, and 16 GT/s equalization. Incorrect consumers can cause subtle failures in link training, interrupt delivery, isolation, error reporting, or power-state transitions.
- This chunk is boundary-split at both ends. It starts with an incomplete `DEV1_EPF1` block and ends after the first 21 RCC endpoint offsets, so per-block completeness cannot be asserted from this chunk alone.
- As a generated offset header, durable fixes should normally be made in the source register database or generator rather than by hand in this file.

## Unresolved Cross-Chunk References

- Lines before 4913 contain the start and most of the `BIF_CFG_DEV1_EPF1_0` block. This chunk only sees its final resizable BAR/router entries, beginning with `PCIE_VF_RESIZE_BAR2_CNTL_BASE_IDX` and `PCIE_VF_RESIZE_BAR3_CAP`.
- Lines before 4938 likely define earlier `DEV1` and `DEV2` configuration blocks and the file guard/header context. Those are needed for whole-file ordering and generation provenance.
- Lines after 7348 continue the `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC` block. The `regRCC_EP_DEV0_0_EP_PCIEP_RESERVED` macro lacks its `_BASE_IDX` pair in this chunk, and subsequent RCC registers are outside the requested range.
- Consumer code and companion mask/shift definitions are outside this chunk. This report cannot determine which offsets are actively used by runtime paths, which are reserved for diagnostics, or which are only generated for completeness.
