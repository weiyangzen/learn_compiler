# Chunk Research: chunk_a4b022adf2fd_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`
Line range: 8790-12895

## Scope

This chunk is a generated-style AMD BIF 5.1 register bitfield header segment. It contains 4,106 preprocessor `#define`s and no executable C code, declarations, types, or functions. The definitions are mask/shift constants for PCIe/BIF register fields, primarily for device/function blocks `D2F3`, `D2F4`, and the beginning of `D2F5`.

The range starts inside `D2F3_PCIE_ERR_CNTL` and ends inside `D2F5_PCIE_LC_CNTL3`, so both boundaries split mask/shift register families across adjacent chunks.

## APIs

- The public API is the macro naming convention `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. Consumers combine these constants with MMIO/PCIe config register values to isolate, test, or compose bitfield values.
- `D2F3_*` macros in this chunk cover the tail of error control, RX control/credits, physical and transaction error injection, link-control/training/equalization registers, strap/HPGI registers, bridge configuration-space fields, PM/PCIe/MSI/vendor/VC capabilities, AER logging, secondary PCIe capability, lane equalization controls for lanes 0-15, ACS, and multicast capability fields.
- `D2F4_*` macros cover a full repeated function block from `PCIE_PORT_INDEX` and low-level `PCIEP_*` registers through TX/RX flow control, link training, PCI config-space capability fields, AER, lane equalization, ACS, and multicast capability registers.
- `D2F5_*` macros begin the next repeated function block, covering `PCIE_PORT_INDEX`, `PCIE_PORT_DATA`, `PCIEP_RESERVED`, `PCIEP_SCRATCH`, hardware debug bits, port control, TX control/request/credit fields, flow-control credits, error/RX control, error injection, and link-control fields through the first mask of `PCIE_LC_CNTL3`.
- The fields are all integral constants suitable for C preprocessor use. There is no local type safety or accessor API in this file; register-read/write helpers elsewhere must apply the constants correctly.

## Control Flow

There is no runtime control flow in this chunk. Inclusion of the header makes the constants available to translation units, and subsequent control flow is entirely in consumers that read or write AMD GPU BIF/PCIe registers.

The structure is mechanically ordered by register block and field order. Most fields are emitted as adjacent mask/shift pairs. Repeated function blocks use identical or near-identical field layouts under different prefixes, for example `D2F3_PCIE_RX_CNTL`, `D2F4_PCIE_RX_CNTL`, and `D2F5_PCIE_RX_CNTL`.

The chunk's source-level sequencing is still important for maintainability: line 10527 transitions from `D2F3` to `D2F4`, line 12465 transitions from `D2F4` to `D2F5`, and line 12895 stops before the corresponding `D2F5_PCIE_LC_CNTL3__LC_AUTO_SPEED_CHANGE_ATTEMPTS_ALLOWED__SHIFT`.

## State

- The chunk describes hardware state, not software state. The encoded fields cover PCIe transaction/RX/TX controls, link training state, link width and speed state, equalization coefficients and presets, PCI config-space status/control bits, AER status/mask/severity bits, MSI/MSI-map fields, virtual-channel resource state, ACS controls, and multicast controls.
- Error and diagnostic fields include `PCIE_ERR_CNTL`, RX ignore controls, physical/transaction error injection masks, AER uncorrectable/correctable status/mask/severity registers, root error status/command fields, lane error status, and header/TLP prefix log registers.
- Link state fields include ASPM/L0s/L1/L2/L3 behavior, receiver detect, speed-change attempts/status, current data rate, negotiated width, lane reversal, equalization request/response values, and per-lane preset/hint fields.
- Resource and identity fields include vendor/device IDs, command/status bits, bridge memory and I/O base/limit fields, bus numbering, interrupt line/pin, PM capability/status fields, PCIe capability/device/link/slot/root fields, VC0/VC1 resources, and multicast address/block/overlay fields.
- Repeated function prefixes (`D2F3`, `D2F4`, `D2F5`) imply per-function register instances; the chunk does not define storage or register addresses for those instances.

## Dependencies

- Consumers need the companion address header for this ASIC block, `bif_5_1_d.h`, to map names such as `ixD2F4_PCIE_LC_SPEED_CNTL` or `ixD2F5_PCIE_LC_CNTL3` to register offsets. This chunk only provides bitfield masks and shifts.
- The file-level include guard and license are outside this line range; successful use depends on the surrounding header remaining syntactically intact.
- Downstream code depends on common AMDGPU register-access idioms that apply masks and shifts consistently, typically through generated register names and helper macros outside this chunk.
- The constants assume 32-bit register fields. Multi-bit masks such as credit counters, timeout selectors, bus numbers, BAR fragments, and equalization coefficients require callers to shift and mask values before writing.
- The same semantic field names recur across `D2F3`, `D2F4`, and `D2F5`; code generation or manual edits must preserve prefix-specific duplication so consumers select the intended PCIe function.

## Risks And Invariants

- Boundary risk: line 8790 is a `__SHIFT` definition whose matching `D2F3_PCIE_ERR_CNTL__CI_NP_SLV_BUF_RD_HALT_STATUS_MASK` is immediately before this chunk. Line 12895 is a mask whose matching `__SHIFT` is immediately after this chunk. Per-field analysis must merge adjacent chunks for complete pair validation.
- Mask/shift pairs must remain numerically consistent. A wrong shift for a correct mask, or vice versa, would silently corrupt register programming.
- Repeated blocks are easy to desynchronize. If a `D2F4` field is updated but the corresponding `D2F3`/`D2F5` field is not, consumers may see function-specific behavior that looks like a hardware issue.
- Some fields are control bits that can affect PCIe link training, power state transitions, error reporting, or error injection. Accidental writes using these masks can force retraining, suppress errors, inject protocol errors, or alter ASPM behavior.
- Several status and log fields share names with write-control fields. Callers must know register access semantics from hardware documentation; this header does not distinguish read-only, write-one-to-clear, sticky, strap, or destructive-control fields.
- The header is generated/register-documentation style. Manual formatting or renaming changes can break code that relies on exact macro names from AMD register tables.

## Unresolved Cross-Chunk References

- The start of `D2F3_PCIE_ERR_CNTL` is before line 8790, including the matching mask for the first visible shift and earlier fields such as ECRC/LCRC generation and AER header-log timeout.
- The remainder of `D2F5_PCIE_LC_CNTL3` and later `D2F5` register families begin after line 12895.
- The complete file-level context, including the include guard and later `#endif`, is outside this chunk.
- Register offset definitions are not in this file chunk and must be resolved through `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_d.h`.
- Actual AMDGPU call sites that include this header and decide when to read or write these fields are outside the requested line range, so this chunk alone cannot determine runtime ordering, locking, or hardware-generation gating.
