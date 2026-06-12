# Chunk Research: chunk_0d920520b6db_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 68488-70949

## Scope

This chunk is a generated AMD NBIO 7.2.0 shift/mask header slice for BIF/PCIe configuration-space register fields under `BIF_CFG_DEV2`. It contains only C preprocessor macros and register-block comments. There are no functions, structs, enums, includes, conditionals, or executable statements.

The range contains 2,132 `#define` lines: 1,066 `__SHIFT` macros and 1,066 `_MASK` macros. It spans 324 visible register comments: 32 comments for the tail of `BIF_CFG_DEV2_EPF0_0` PCIe lane margining registers, 189 comments for a full `BIF_CFG_DEV2_EPF1_0` address block, and 103 comments for the beginning-to-middle of the following `BIF_CFG_DEV2_EPF2_0` address block. Two explicit generated address-block markers appear: `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp` at line 68778 and `nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp` at line 70094.

## APIs And Data Defined

- The public API surface is a set of generated constants named `BIF_CFG_DEV2_<EPF>_<INSTANCE>_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV2_<EPF>_<INSTANCE>_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants encode the starting bit position of a field. `_MASK` constants encode the in-register field bitmask, using integer literals such as `0x0001L`, `0xFFFFL`, and `0xFFFFFFFFL`.
- The header slice provides field layout metadata only. It does not define register offsets, register accessors, value enums, validation logic, or hardware sequencing.
- Lines 68488-68775 define `BIF_CFG_DEV2_EPF0_0_LANE_[0-15]_MARGINING_LANE_CNTL` and matching `..._STATUS` field metadata. Each lane has `RECEIVER_NUMBER`, `MARGIN_TYPE`, `USAGE_MODEL`, and `MARGIN_PAYLOAD` fields, with status variants carrying the same bit layout and `_STATUS` field names.
- Lines 68778-70091 define the `BIF_CFG_DEV2_EPF1_0` PCI configuration and extended capability register field masks. This includes conventional config-space identity/control/status registers, BAR and ROM/CIS/adaptor fields, MSI/MSI-X tables, PCIe capability blocks, AER status/mask/severity/logging, enhanced BAR capabilities, power budget, DPA, ACS, PASID, ARI, TPH requester capability/control, and all visible TPH steering table entries 0-63.
- Lines 70094-70949 begin the parallel `BIF_CFG_DEV2_EPF2_0` register-field block. The visible EPF2 portion repeats the same base PCI config, PCIe capability, MSI/MSI-X, vendor-specific, AER, BAR, power budget, and DPA capability layout through `PCIE_DPA_LATENCY_INDICATOR`.
- Many EPF1 and EPF2 definitions mirror standard PCI/PCIe bitfields: command bits, status bits, class code, header/BIST, capability list pointers, power-management capability/status, PCIe device/link capability/control/status, MSI/MSI-X capability fields, AER error bits and header logs, ACS/PASID/ARI/TPH controls, and DPA/power-budget fields.
- Full-width data/log registers are exposed with `0xFFFFFFFFL` masks, for example AER header logs and TLP prefix logs. Narrow 8-bit, 16-bit, and bitfield masks dominate the conventional config and capability registers.

## Control Flow

There is no runtime control flow in this chunk. These macros become part of control flow only when included by driver code that programs or reads NBIO PCIe configuration registers.

The implied consuming flow is:

1. A driver source includes this `*_sh_mask.h` header with the matching NBIO 7.2.0 offset/address header.
2. Register helpers combine an offset macro with a field's `_MASK` and `__SHIFT` macros.
3. Write paths shift a logical value into position, mask it, and update the target register, often through generated AMDGPU register access macros.
4. Read paths mask and shift hardware register values back into logical fields.
5. Capability-management flows may walk capability headers using `CAP_ID`, `CAP_VER`, and `NEXT_PTR`, but this header only supplies the bit positions for those fields.

Several hardware procedures are visible as field families rather than code: PCI command/status programming, power-management status/control updates, PCIe link capability/control/status handling, MSI/MSI-X setup, AER status clearing/masking/severity programming, TPH steering table programming, DPA substate/power information reporting, and per-lane PCIe margining control/status exchange.

## State And Data Effects

- This header has no mutable software state and performs no I/O by itself.
- Consumers can use the macros to mutate device hardware state in NBIO BIF PCI configuration space, especially command enables, power-management controls, PCIe link/device controls, interrupt capabilities, AER masks/severities, BAR sizing controls, DPA controls, ACS/PASID/ARI enables, TPH requester steering, and EPF0 lane margining controls.
- Status and log fields expose hardware state to software. Examples include PCI status bits, PME status, link/device status, AER correctable/uncorrectable error statuses, first-error pointers, header/TLP prefix logs, DPA status, and margining lane status payload fields.
- Some fields are paired command/status or enable/capability relationships. Examples include `MARGINING_*` control versus status fields, `ECRC_CHECK_CAP` versus `ECRC_CHECK_EN`, capability fields versus control-enable fields for ACS/PASID/ARI/TPH, and DPA capability/status/control fields.
- EPF1 includes a complete 64-entry TPH steering table region, each with lower and upper 8-bit entries. Consumers that program the table must preserve the paired low/high byte layout.
- EPF1 and EPF2 register groups are deliberately parallel. A consumer or generated accessor must select the correct EPF prefix; the field layout similarity does not imply the same address.

## Dependencies

- The matching NBIO 7.2.0 offset header is required to map these field names to MMIO/config-space register addresses. This chunk only defines bit layout.
- Consumers depend on AMDGPU/NBIO register helper macros that token-paste register names with `__SHIFT` and `_MASK` suffixes and apply read-modify-write operations.
- Hardware semantics depend on the PCI/PCIe specification and AMD NBIO register database used to generate this file. The meanings and valid values for many multi-bit fields are not encoded here.
- EPF1 and EPF2 definitions depend on adjacent generated address blocks for full per-function coverage. EPF0 lane margining starts before this chunk, and EPF2 continues after this chunk.
- Interrupt, AER, ACS/PASID/ARI/TPH, DPA, BAR, and power-management behavior depends on driver code outside this header to sequence reads/writes and respect capability presence.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can corrupt PCI command bits, link controls, interrupt configuration, error reporting, BAR sizing, power-management state, TPH steering, or lane margining transactions.
- Macro names are part of the generated API. Token-pasting users require exact register and field spellings, including `EPF1` versus `EPF2`, `_64` suffixes, numbered BAR/log/table registers, and names such as `DBESL_DBESLD`, `CORR_INT_ERR`, `HDR_LOG_OVFL`, and `TPH_ST_*`.
- Each visible field in this range has both a shift and mask definition. Any automated checker should preserve that pairing and should account for repeated parallel EPF1/EPF2 layouts.
- Multi-bit fields must not be treated as booleans. Examples include class code bytes, BAR size/index fields, payload/read-request sizes, link speed/width, extended tag controls, AER severity/status groups, DPA latency/power allocation fields, and TPH steering entries.
- Status bits may be write-one-to-clear or otherwise side-effectful in real PCIe hardware. This header cannot express those access semantics, so consumers must not infer safe writes from masks alone.
- Capability-list fields (`CAP_ID`, `CAP_VER`, `NEXT_PTR`) are just bit layouts. Incorrect `NEXT_PTR` use in external code could mis-walk PCIe extended capabilities.
- The high degree of EPF1/EPF2 duplication increases copy/paste risk. Using an EPF1 field macro with an EPF2 offset, or vice versa, may compile in macro-heavy code but describe the wrong register block.
- Some fields are reserved or spec-evolution-sensitive. Read-modify-write users should preserve unrelated bits unless hardware documentation says otherwise.

## Unresolved Cross-Chunk References

- Lines before 68488 define the preceding EPF0 margining capability and port-level fields. The visible slice starts at lane 0 margining lane control, so the containing `PCIE_MARGINING_ENH_CAP_LIST`, `MARGINING_PORT_CAP`, and `MARGINING_PORT_STATUS` context is only visible from the nearby preceding chunk.
- EPF0 lane margining offset/address macros are not present here, so the physical placement of each lane control/status register remains external.
- Lines after 70949 continue the `BIF_CFG_DEV2_EPF2_0` block after `PCIE_DPA_LATENCY_INDICATOR`, including at least DPA status/control/substate allocation and later enhanced capability groups visible in the adjacent file context.
- EPF1 may have prior or following related address blocks for other functions/devices not visible here. This chunk contains the complete visible EPF1 block between the two address-block markers, but not the global NBIO register map.
- The driver code that consumes these macros is outside this chunk, so actual sequencing for MSI/MSI-X programming, AER handling, DPA control, ACS/PASID/ARI enablement, TPH table programming, and PCIe margining remains unresolved.
