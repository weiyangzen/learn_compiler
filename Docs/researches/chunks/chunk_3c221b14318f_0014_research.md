# Chunk Research: chunk_3c221b14318f_0014

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 31803-34283

## Scope

This chunk is a generated-style AMD NBIO 7.2.0 register shift/mask header slice. It contains only C preprocessor constants: `#define <REGISTER>__<FIELD>__SHIFT <bit>` and `#define <REGISTER>__<FIELD>_MASK <mask>`. There are no functions, types, inline helpers, runtime expressions, include directives, or conditional compilation blocks in the selected range.

The range starts inside `BIFPLR6_PCIE_ESM_CAP_5` and ends on the comment for `BIF_BX0_BIF_SLV_TRANS_PENDING_VF`, before that register's field definitions.

## APIs and Defined Surface

The public API surface is the macro namespace exported by this header to AMD GPU driver code that programs NBIO/BIF/RCC PCIe registers. Consumers pair these macros with register-address macros from companion `*_d.h` headers or generated register accessor helpers.

Major macro groups in this chunk:

- `BIFPLR6_PCIE_ESM_CAP_5` through `BIFPLR6_PCIE_ESM_CAP_7`: ESM capability bitmap fields for data-rate steps from 19.0G through 28.0G. The chunk only includes the tail shift definitions for `ESM_21P6G`-`ESM_21P9G` plus all visible masks for `CAP_5`; `CAP_6` covers 22.0G-24.9G; `CAP_7` covers 25.0G-28.0G.
- `BIFPLR6_PCIE_DLF_ENH_CAP_LIST`, `BIFPLR6_DATA_LINK_FEATURE_CAP`, and `BIFPLR6_DATA_LINK_FEATURE_STATUS`: PCIe extended capability list fields, local/remote Data Link Feature support, scaled flow control support, and DLF exchange/valid bits.
- `BIFPLR6_PCIE_PHY_16GT_ENH_CAP_LIST`, `BIFPLR6_LINK_*_16GT`, parity mismatch status, and per-lane `BIFPLR6_LANE_0`-`BIFPLR6_LANE_15_EQUALIZATION_CNTL_16GT`: PCIe 16GT capability/status and lane equalization preset fields.
- `BIFPLR6_PCIE_MARGINING_ENH_CAP_LIST`, `BIFPLR6_MARGINING_PORT_*`, and `BIFPLR6_LANE_0`-`BIFPLR6_LANE_15_MARGINING_LANE_*`: lane margining command/status fields for receiver number, payload, ready status, software control, errors, and margin coordinates.
- `BIFPLR6_PCIE_CCIX_*`: CCIX capability headers, ESM capability/status/control, required/optional data-rate support, ESM calibration/equalization control, 20GT and 25GT per-lane equalization presets, and optimized TLP format support/enable.
- `BIF_BX_PF0_*`: indirect MM and RSMU index/data register fields for the `nbio_nbif0_bif_bx_pf_SYSPFVFDEC:1` block.
- `BIF_BX0_*` system decode fields: PCIe index/data windows, SBIOS/BIOS scratch registers, RLC/VCE/UVD interrupt controls, and GFX MMIO register CAM address/remap/completion controls.
- `RCC_STRAP0_*`: strap configuration for BIF, downstream port 0, endpoint function 0, and endpoint function 1. These fields configure link-generation capabilities, VGA/BIOS ROM/memory apertures, SR-IOV/ATS/PASID/MSI/MSI-X/ACS/AER/DPA/PME/FLR capabilities, BAR sizing, class/vendor/device IDs, power-management timers, and link-down behavior.
- `RCC_EP_DEV0_0_*`, `RCC_DWN_DEV0_0_*`, and `RCC_DWNP_DEV0_0_*`: endpoint and downstream PCIe control/status fields for error reporting, interrupt enable/status, hidden configuration decode, DPA, LTR, requester ID, TX/RX overrides, link speed straps, FLR behavior, and downstream link notifications.
- `RCC_DEV0_EPF0_0_*`: endpoint-function RCC error logs, doorbell aperture enable fields, config memory-size/reserved fields, and IOV function identifier/enable fields.
- `RCC_DEV0_0_*`: RCC device-level controls for SR-IOV invalid access interrupts, BACO request disables, reset enable, VDM support, margining parameter capability registers, GPU IOV region/host VM/console IOV settings, peer register ranges, PCIe bus/control sizing, config aperture sizing, XDMA bounds, feature-control exception handling, bus-number lists, peer FB offsets, dev/function lists, link controls, requester ID restore, LTR switch control, and multi-host arbitration.
- `BIF_BX0_*` BIF decode fields near the end: BIF strap, MM indirect-access disable, bus coherency/traffic-class/flush behavior, scratch registers, reset controls, MM config register selector, interrupt control, CLKREQB pad control, BIF feature controls, doorbell control/interrupt control, FB read/write enables, RAS interrupt vector select, and master transaction pending status.

Some comment-only register headings in this range have no field macros in this chunk, including `BIF_BX0_CC_BIF_BX_PINSTRAP0`, `RCC_STRAP0_RCC_BIF_STRAP6`, `RCC_STRAP0_RCC_DEV0_EPF1_STRAP10`, `RCC_STRAP0_RCC_DEV0_EPF1_STRAP11`, `RCC_STRAP0_RCC_DEV0_EPF1_STRAP12`, and `RCC_STRAP0_RCC_DEV0_EPF1_STRAP7`.

## Control Flow

There is no executable control flow. The only ordering is declarative:

1. Register comments identify the current hardware register.
2. One or more `__SHIFT` macros define field start positions.
3. Matching `_MASK` macros define bit masks for those fields.
4. `addressBlock` comments partition register groups by hardware block.

Any runtime control flow is in external driver code that includes this header, reads/writes register values, applies masks, and shifts values into or out of fields.

## State and Hardware Semantics

The state described here is hardware register state, not software-owned state. The macros encode:

- PCIe link capabilities and training state: 16GT link status, lane equalization presets, margining controls/status, CCIX ESM status/control, link speed straps, and link/reset controls.
- PCIe capability advertisement and strap state: device/vendor/class IDs, ACS/AER/ATS/PASID/DPA/MSI/MSI-X/PME/FLR capabilities, BAR/aperture sizing, VGA disable, ROM enable, and SR-IOV VF mapping.
- Interrupt and error-reporting state: RLC/VCE/UVD interrupt controls, endpoint/downstream PCIe interrupt enable/status, AER header-log timer expiration bits, invalid SR-IOV access status, doorbell/RAS interrupt status/clear/disable bits, and RAS vector selection.
- Address translation and aperture state: indirect MM/RSMU windows, PCIe index/data windows, GFX MMIO CAM address/remap/completion tables, doorbell aperture enables, config memory sizes, peer register ranges, peer FB offsets, XDMA lower/upper bounds, GPU IOV regions, and host VM enable.
- Power-management and link-management state: LTR control, PME timer, ASPM/L1/LDN strap timers, emergency power reduction straps, CLKREQB pad fields, immediate PMI disable bits, and BACO request disables.

The macros do not encode reset defaults, access permissions, volatile behavior, or read/modify/write ordering requirements. Those details must come from register documentation, companion generated headers, or driver call sites.

## Dependencies

This chunk depends on external context for meaning and use:

- Companion address-definition headers are needed to map these shift/mask macros to actual MMIO/SMN register offsets.
- Register access helpers elsewhere in the AMDGPU driver are needed to perform reads, writes, and read-modify-write operations.
- The naming convention depends on generated AMD ASIC register schemas: `<block/register>__<field>__SHIFT` and `<block/register>__<field>_MASK`.
- Hardware interpretation depends on NBIO 7.2.0 PCIe/BIF/RCC documentation. The names indicate semantics, but this header alone does not document legal values or side effects.
- Many groups are lane-indexed or instance-indexed (`LANE_0`-`LANE_15`, `*_0`-`*_2`, `PEER0`-`PEER3`, DPA substates 0-7), so consumers must select the macro matching the target hardware lane/function/instance.

## Risks and Edge Cases

- The chunk begins mid-register. `BIFPLR6_PCIE_ESM_CAP_5` field shifts for earlier fields are above line 31803; a merged analysis must combine the previous chunk for the full register definition.
- The chunk ends at a register heading. `BIF_BX0_BIF_SLV_TRANS_PENDING_VF` has no field definitions in this range; its macros continue in the next chunk.
- Because these are raw masks and shifts, incorrect pairing of a field mask with the wrong register address can silently program unrelated bits.
- Several masks cover multi-bit fields (`LOCAL_DLF_SUPPORTED_22_1`, margining coordinates, BAR sizes, bus numbers, payload/read request sizes, aperture sizes, class codes, device IDs, etc.). Call sites must shift and range-check values before OR-ing them into a register value.
- Full-width masks such as `0xFFFFFFFFL` describe entire registers. Read-modify-write code must avoid using them as clear masks unless overwriting the whole register is intended.
- Some masks use `L` suffixed constants up to `0x80000000L`. On targets where `long` width/sign differs, consumers should keep values in unsigned 32-bit register types to avoid sign-extension surprises.
- Comment-only register headings may represent reserved/unimplemented registers or registers whose fields are defined elsewhere. Treating them as complete definitions from this chunk would be misleading.
- Hardware fields with names like `*_CLEAR`, `*_STATUS`, `*_DIS`, `*_RESET_EN`, `*_FLR_*`, `*_ERR_REPORTING_DIS`, and `*_HWINIT_WR_LOCK` likely have side effects or policy implications when written; this header does not specify write-one-to-clear or lock semantics.

## Unresolved Cross-Chunk References

- Previous chunk: complete `BIFPLR6_PCIE_ESM_CAP_5` shifts from `ESM_19P0G` through at least `ESM_21P5G`, and likely preceding `BIFPLR6_PCIE_ESM_CAP_4` context.
- Next chunk: field macros for `BIF_BX0_BIF_SLV_TRANS_PENDING_VF` and subsequent `BIF_BX0` register definitions.
- Companion non-`sh_mask` headers: register addresses and offsets for all names in this range, especially address blocks `nbio_nbif0_bif_bx_pf_SYSPFVFDEC:1`, `nbio_nbif0_bif_bx_SYSDEC:1`, `nbio_nbif0_rcc_strap_BIFDEC1`, `nbio_nbif0_rcc_ep_dev0_BIFDEC1:1`, `nbio_nbif0_rcc_dwn_dev0_BIFDEC1:1`, `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1:1`, `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1`, `nbio_nbif0_rcc_dev0_BIFDEC1:1`, and `nbio_nbif0_bif_bx_BIFDEC1:1`.
- Driver call sites: actual semantics for programming margining, CCIX ESM, SR-IOV, doorbells, GFX MMIO CAM, peer FB offsets, and reset/interrupt controls are determined outside this generated macro slice.
