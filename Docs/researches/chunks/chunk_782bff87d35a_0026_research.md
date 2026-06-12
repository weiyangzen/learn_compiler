# Chunk Research: chunk_782bff87d35a_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 61497-63918

## Scope

This chunk is a generated AMD NBIO 2.3 shift/mask header slice. It contains only preprocessor constants and register-group comments: 2,146 `#define` entries in the requested range, split into 1,079 `__SHIFT` constants and 1,067 `_MASK` constants, plus 270 `//` comment lines. There are no functions, structs, enums, include directives, conditionals, runtime branches, assignments, or local variables.

The range starts in the middle of the `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL` register definition, after all of that register's shift constants are already visible but before its masks are complete. It then covers the rest of the visible `VF5` PCIe capability/AER/ATS/ARI field-layout block, complete generated blocks for `VF6` and `VF7`, and most of the `VF8` block. The final visible group is `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_UNCORR_ERR_STATUS`; the next group, `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_UNCORR_ERR_MASK`, begins after the requested range.

## APIs And Exported Surface

The exported API is a C preprocessor namespace for AMDGPU register helpers. Each hardware field is represented by generated constants of the form:

- `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>__SHIFT`: the field's low bit position.
- `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>_MASK`: the field's already-positioned mask.

Consumers are expected to pair these constants with matching register address macros from companion NBIO headers and with common AMD register helpers or token-pasting field macros. This chunk provides field layout metadata only; it does not provide addresses, accessors, reset values, locking, polling, or write sequencing.

Visible register families include:

- For the tail of `VF5`: PCIe device/link capability, control, and status registers; MSI and MSI-X capability fields; vendor-specific extended capability fields; advanced error reporting status/mask/severity/capability/log fields; ATS capability/control; and ARI capability/control.
- For complete `VF6` and `VF7` blocks: standard PCI configuration header fields, BAR fields, capability pointer and interrupt fields, PCIe base/device/link capability groups, capability 2/link 2 groups, MSI/MSI-X, vendor-specific extended capability, AER, ATS, and ARI fields.
- For `VF8`: the same standard PCI header, PCIe capability, MSI/MSI-X, vendor-specific extended capability, AER enhanced capability header, and uncorrectable error status fields through `TLP_PREFIX_BLOCKED_ERR_STATUS`.

The visible address-block comments identify generated SR-IOV virtual-function configuration spaces:

- `nbio_nbif0_bif_cfg_dev0_epf0_vf6_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf7_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf8_bifcfgdecp`

The `VF5` address block begins before this chunk.

## Control Flow

There is no local runtime control flow. The only ordering is declarative and follows generated PCI configuration-space layout:

1. Finish the `VF5` PCIe device/link and extended capability field definitions that began in the previous chunk.
2. Emit complete, mechanically repeated field definitions for `VF6`.
3. Emit complete, mechanically repeated field definitions for `VF7`.
4. Start and partially emit the same field sequence for `VF8`, ending during the AER uncorrectable error status group.

Runtime behavior comes entirely from external AMDGPU/NBIO code that includes this header. A typical consumer path is: select a VF register address, use the matching `__SHIFT` and `_MASK` constants to compose or extract a register value, then issue a PCI config-space or MMIO read/modify/write through driver helpers. This chunk does not encode which fields are read-only, write-one-to-clear, sticky, self-clearing, firmware-owned, or safe to write.

## State And Data Model

This chunk describes hardware register bit layout, not mutable software state.

The standard PCI header portions for `VF6`, `VF7`, and `VF8` define identity and configuration fields: vendor/device IDs, command/status bits, class-code bytes, cache line and latency fields, header/BIST fields, six base address registers, CardBus CIS pointer, adapter/subsystem ID fields, ROM BAR, capability pointer, interrupt line/pin, and min/max latency.

The PCIe capability portions model virtual-function link and device state:

- `COMMAND` and `STATUS` fields cover I/O, memory, bus master, parity, SERR, interrupt disable, capability-list presence, error status, and transaction state bits.
- `DEVICE_CAP`, `DEVICE_CNTL`, and `DEVICE_STATUS` cover payload size, extended tags, phantom functions, acceptable latencies, role-based error reporting, FLR capability/initiation, error enables, no-snoop and relaxed ordering controls, max read request size, pending transactions, and detected errors.
- `LINK_CAP`, `LINK_CNTL`, and `LINK_STATUS` cover advertised speed/width, ASPM/power-management capabilities, link disable/retrain/common clock controls, bandwidth interrupts, negotiated width/speed, link training, slot clock, data-link active state, and bandwidth status.
- `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2` cover completion timeout, ARI, atomic operations, IDO, LTR, ten-bit tags, OBFF, TLP prefix handling, supported link speeds, autonomous speed disable, compliance controls, de-emphasis/equalization, crosslink, DRS, and downstream presence fields.

Interrupt capability state is represented through MSI and MSI-X groups. MSI fields include capability ID/next pointer, enable and multi-message controls, 64-bit and per-vector-mask capability bits, message address/data fields, mask fields, and pending fields. MSI-X fields include capability ID/next pointer, table size, function mask, enable, table BAR indicator/offset, and PBA BAR indicator/offset.

Advanced PCIe error-reporting state is represented through AER enhanced capability headers, uncorrectable error status/mask/severity groups, correctable error status/mask groups, AER capability/control, header logs, and TLP prefix logs. The repeated uncorrectable fields include DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic-op egress blocked, and TLP prefix blocked status or control bits. Correctable fields include receiver error, bad TLP/DLLP, replay rollover, replay timeout, advisory non-fatal, corrected internal error, header log overflow, and reserved bits.

ATS and ARI groups describe extended capability headers and compact controls: ATS invalidate queue depth, page-aligned request support, STU and enable fields, ARI MFVC/function-group capability, ACS function-group capability, next-function number, and ARI MFVC/ACS enable/function-group controls.

## Dependencies

This chunk depends on the rest of `nbio_2_3_sh_mask.h` for the include guard, license/generator context, earlier/later chunks, and complete register group definitions. It also depends on sibling generated NBIO headers:

- `nbio_2_3_offset.h` for the actual `cfgBIF_CFG_DEV0_EPF0_VF*_0_*` register addresses or offsets.
- `nbio_2_3_default.h` for matching reset/default values where consumers compare against generated defaults.

Runtime dependencies are external to this slice: AMDGPU NBIO, PCIe, SR-IOV, AER, ATS, ARI, MSI, and MSI-X code determines when these registers are read or written and what access method is used. PCI/PCIe specification semantics and AMD ASIC register documentation define reserved bits, side effects, and legal values; this header only captures bit positions and masks.

Macro-name regularity is an important dependency. The `VF6`, `VF7`, and `VF8` blocks are generated as near-identical namespaces distinguished primarily by the `VF<n>` token. Any token-pasting consumer or generated table must preserve that VF number exactly.

## Risks And Review Notes

- The chunk boundaries split definitions. The first visible lines continue `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL`, while the requested range ends before `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_UNCORR_ERR_MASK` is complete. The shift/mask count imbalance in this slice is expected from these boundaries.
- These constants are hardware contract data. A one-bit shift or mask error can cause driver code to report invalid PCIe capabilities, write the wrong control bit, miss an error status, or corrupt MSI/MSI-X/AER/ATS/ARI programming.
- Repeated VF blocks are easy to audit by pattern but easy to damage by manual editing. A wrong `VF6`/`VF7`/`VF8` token can compile while targeting the wrong virtual-function config space.
- Many fields are operationally sensitive: `INITIATE_FLR`, `RETRAIN_LINK`, error mask/severity bits, MSI/MSI-X enable and mask bits, ATS enable, ARI controls, completion timeout controls, and link speed/compliance fields can alter device behavior if written incorrectly.
- The header does not distinguish access semantics. Status and error bits may be sticky or write-one-to-clear; control bits may be self-clearing; reserved bits may require preserved writes. None of that can be proven from this chunk alone.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks with an `L` suffix should be handled as register bit patterns in suitably wide unsigned types, not as signed arithmetic values.
- Some generated field names include words such as `MASK` as part of the hardware field name, producing identifiers like `...PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK__SHIFT`. Consumers and reviewers must distinguish that embedded field name from the generated `_MASK` suffix.
- `RESERVED` fields are explicitly represented for some registers. They document layout, but writes to reserved bits should still follow the external hardware specification rather than treating the visible mask as permission to modify them.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the beginning of the `VF5` address block and the earlier `VF5` standard PCI header, PCIe capability-list, PCIe capability, device capability, and leading `DEVICE_CNTL` definitions.
- The previous chunk also provides the missing context that explains why this range starts with `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL` shift/mask definitions rather than an address-block comment.
- The next chunk is needed for the rest of `VF8` AER definitions, starting with `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_UNCORR_ERR_MASK` and likely continuing through uncorrectable severity, correctable errors, logs, ATS, and ARI.
- Later chunks are needed for subsequent VF blocks beyond `VF8`; earlier chunks are needed for VF blocks before `VF5`.
- Companion offset/default headers are required to map these field definitions to addresses and reset values. This chunk alone cannot identify register locations or defaults.
- Runtime consumers outside this slice are required to determine which macros are actually used, which fields are read-only or write-sensitive, and what ordering is required for FLR, link retraining, MSI/MSI-X programming, AER clearing/masking, ATS enablement, and ARI control.
