# Chunk Research: chunk_5189f101290b_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`
Line range: 15000-17887

## Scope

This chunk is part of a generated AMD NBIO 2.3 register-default header. It contains only preprocessor constants and address-block comments; there are no functions, structs, enums, includes, or executable statements in the requested range.

The range starts in the middle of the `cfgBIF_CFG_DEV0_EPF1_1_*` PCIe extended capability defaults, then defines complete default-value groups for endpoint functions `EPF2` and `EPF3`, and then begins the repeated virtual-function defaults for `EPF0_VF0` through part of `EPF0_VF27`. The final visible line is `cfgBIF_CFG_DEV0_EPF0_VF27_1_PCIE_CORR_ERR_STATUS_DEFAULT`, so the `VF27` address block continues past this chunk.

## APIs And Exports

The exported interface is a set of `#define` macros ending in `_DEFAULT`. Consumers include the header to obtain reset/default values for generated NBIO register symbols. The directly related runtime code is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, which includes this file together with `nbio_2_3_offset.h` and `nbio_2_3_sh_mask.h`.

Visible macro families include:

- Tail of `cfgBIF_CFG_DEV0_EPF1_1_*`: PCIe ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data link feature, 16 GT PHY/equalization, lane margining, VF resize BAR, and GPU IOV vendor-specific mailbox/framebuffer/scheduler defaults.
- Full `cfgBIF_CFG_DEV0_EPF2_1_*`: PCI configuration-space defaults for an AMD endpoint with vendor ID `0x1002`, device ID `0x7316`, class code pieces (`BASE_CLASS` `0x0c`, `SUB_CLASS` `0x03`, `PROG_INTERFACE` `0x30`), PCIe capability defaults, MSI/MSI-X defaults, AER masks/severity, BAR/power budget/DPA/ACS/PASID/ARI/TPH defaults, and TPH steering table entries `0..63`.
- Full `cfgBIF_CFG_DEV0_EPF3_1_*`: similar endpoint-function defaults for device ID `0x7314`, subclass `0x80`, interrupt pin `0x04`, mostly matching EPF2 PCIe/AER/BAR/DPA/PASID/TPH layout but with a different PMI default and MSI message-control default.
- Repeated `cfgBIF_CFG_DEV0_EPF0_VF<N>_1_*` defaults for virtual functions. Fully visible VFs are `VF0` through `VF26`; `VF27` is partial. Each visible VF block has default-zero IDs/status/control fields, an adapter ID of `0x73101002`, capability pointer `0x48`, PCIe capability-list pointer `0xa000`, link capability `0x00000d04`, link capability 2 `0x0000001e`, MSI capability-list pointer `0xc000`, MSI message-control `0x82`, vendor-specific enhanced capability list `0x11000000`, AER enhanced capability list `0x20020000`, ATS enhanced capability list `0x2c000000`, and disabled ARI defaults.

These macros are compile-time constants. They are not type-checked beyond C preprocessor substitution, and their semantic meaning depends on the matching register address and bit-mask definitions in companion generated headers.

## Control Flow

There is no runtime control flow in this chunk. The effective "flow" is the generated declaration order:

1. Continue an already-open `EPF1` endpoint-function default group from the previous chunk.
2. Start `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` at line 15222 and emit the EPF2 defaults.
3. Start `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` at line 15416 and emit the EPF3 defaults.
4. Start virtual-function blocks at line 15610, with one nearly identical `EPF0_VF<N>` block every 82 source lines through `VF27`.

The ordering matters for generated-header consistency and human diff review, but C compilation does not depend on the ordering of these independent macro definitions unless a later macro of the same name redefines an earlier value. No duplicate definitions are visible in this range.

## State And Data Model

The state represented here is hardware reset/default register content, encoded as 32-bit hexadecimal literals. Most values are zero, indicating disabled features, empty tables, unprogrammed BARs, or clear status registers.

Notable nonzero defaults include:

- EPF1 PCIe capability-chain and feature defaults: enhanced capability list identifiers such as ACS `0x2b000000`, ATS `0x2c000000`, page request `0x2d000000`, PASID `0x2f000000`, SR-IOV `0x37000000`, TPH requester `0x40000000`, data link feature `0x41010025`, 16 GT PHY `0x44010026`, and margining `0x4c010027`.
- EPF1 lane defaults: Gen3 equalization controls use `0x00007f00`, 16 GT equalization controls use `0x000000f0`, and margining lane controls use `0x00009c38`.
- EPF1 and endpoint BAR defaults: resize/BAR1 control uses `0x00000020`; most other BAR controls are zero.
- EPF1 GPU IOV offsets default to `0x0012000c`; per-VF framebuffer and scheduler/mailbox defaults are zero.
- EPF2/EPF3 PCI identity and class defaults expose AMD vendor ID `0x1002`, adapter IDs combining the device ID and vendor ID, PCI capability pointers, PCIe link capability values, AER masks, and TPH table defaults.
- VF blocks model unconfigured virtual PCI functions: identity fields are zero, but adapter ID, capability pointers, link capabilities, MSI capability metadata, vendor-specific/AER/ATS enhanced capability pointers, and PCIe capability identifiers remain present.

There is no mutable software state in the file. Runtime state changes happen in consumers that read or write hardware registers using offsets and masks from companion headers.

## Dependencies

This chunk depends on the header guard and license/header prologue earlier in `nbio_2_3_default.h`. It also depends semantically on adjacent generated files:

- `nbio_2_3_offset.h` maps the same register names to offsets and base indices.
- `nbio_2_3_sh_mask.h` maps register fields to shifts and masks.
- `nbio_v2_3.c` includes all three headers and provides the runtime AMDGPU NBIO operations that read, write, and field-update NBIO registers.

The macro names follow generated AMD register naming conventions: `cfgBIF_CFG_DEV0` identifies PCI/BIF configuration space for device 0, `EPF<N>` identifies endpoint functions, `VF<N>` identifies SR-IOV virtual functions, and the `_DEFAULT` suffix distinguishes reset/default values from offsets or bit masks.

## Risks And Edge Cases

- Because this is generated register data, manual edits are risky. A one-digit change can silently alter a hardware default used by diagnostics, reset programming, or register comparison code.
- The repeated VF blocks are visually easy to misreview. `VF0` through `VF26` are complete in this chunk, while `VF27` is truncated by the chunk boundary; any merged report must avoid treating the visible `VF27` subset as a complete block.
- EPF1 begins before this chunk. The range starts at lane 4 equalization control and omits earlier EPF1 identity, standard PCI capability, DPA, and lane 0-3 equalization defaults.
- Many enabled-looking enhanced capability-list values coexist with zero capability/control fields. This likely reflects capability-chain layout metadata, not necessarily enabled runtime functionality.
- There is no local validation that default values match the companion offset/mask tables. Consistency must be preserved by the upstream register-generation process or by cross-checking neighboring generated headers.
- The macros are untyped integer literals. Call sites must use the correct register width and should not infer signedness from the literal spelling.

## Unresolved Cross-Chunk References

- Previous chunks contain the beginning of `cfgBIF_CFG_DEV0_EPF1_1_*`, including the address-block marker and earlier PCIe capability defaults. Those are needed to summarize EPF1 as a whole.
- Later chunks contain the rest of `EPF0_VF27` and likely additional `EPF0_VF<N>` blocks after `VF27`. The complete VF count and any final virtual-function pattern differences are not visible here.
- Any whole-file report should correlate these `_DEFAULT` values with the matching offsets in `nbio_2_3_offset.h` and masks in `nbio_2_3_sh_mask.h`; this chunk alone does not expose register addresses or field layouts.
- Actual runtime use is outside this header. `nbio_v2_3.c` includes the file, but this chunk does not show which of these specific endpoint-function or VF default macros are referenced by compiled code versus retained as generated register metadata.
