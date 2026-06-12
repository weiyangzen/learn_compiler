# Chunk Research: chunk_1201f8941e7d_0037

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 87377-89802

## Scope

This chunk is a generated AMD NBIO 7.7.0 shift/mask header slice for PCIe/NBIO register fields. It contains only C preprocessor constants: `__SHIFT` and `_MASK` macros grouped under register-name comments, plus one visible generated address-block comment at the transition into `nbio_pcie1_bifplr1_cfgdecp`. There are no functions, structs, enums, executable statements, include directives, or include-guard transitions in this range.

The range starts in the tail of `BIFPLR0_1_PCIE_RP_PIO_EXCEPTION`, after the field shift macros and several masks for that register were defined in the previous chunk. It ends on the `//BIFPLR1_1_PCIE_MC_OVERLAY_BAR1` register comment; the shift and mask macros for that final commented register are outside the requested line window. Within the requested lines there are 2,163 `#define` directives and 261 comment lines, most of them register group markers.

## APIs And Data Defined

The public API surface is the generated macro namespace:

- `BIFPLR0_1_*__<FIELD>__SHIFT` and `BIFPLR0_1_*__<FIELD>_MASK` for the continued PCIe root-port/link-register group.
- `BIFPLR1_1_*__<FIELD>__SHIFT` and `BIFPLR1_1_*__<FIELD>_MASK` after the address-block transition to `nbio_pcie1_bifplr1_cfgdecp`.

These macros are consumed with paired address definitions from `nbio_7_7_0_offset.h`, such as `regBIFPLR0_1_PCIE_ESM_CAP_LIST`, `regBIFPLR0_1_MARGINING_PORT_CAP`, `regBIFPLR1_1_LINK_CNTL`, `regBIFPLR1_1_PCIE_UNCORR_ERR_STATUS`, and `regBIFPLR1_1_PCIE_MC_OVERLAY_BAR0`. The chunk supplies field layout only: bit positions and masks. It does not supply reset values, access permissions, legal enumerations, side-effect semantics, or hardware programming order.

Major visible register families:

- Root Port PIO diagnostic tail for `BIFPLR0_1`: the remaining `PCIE_RP_PIO_EXCEPTION` memory completion/error masks, four 32-bit TLP header-log registers, and four 32-bit TLP prefix-log registers.
- PCIe ESM capability group for `BIFPLR0_1`: enhanced capability list fields, vendor/header fields, status/control fields, and `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7`, which encode supported ESM rates from 8.0G upward through high per-0.1G enumerated bit positions.
- Data Link Feature and 16 GT/s PHY capability groups for `BIFPLR0_1`: data-link feature capability/status, 16 GT/s enhanced capability list, link capability/control/status, parity mismatch status, and lane 0-15 equalization-control fields.
- PCIe lane margining for `BIFPLR0_1`: margining port capability/status and lane 0-15 margining control/status fields for software margining commands, payloads, timing/voltage parameters, ready/busy flags, sample count, and error count.
- CCIX/ESM and high-rate link fields for `BIFPLR0_1`: CCIX capability/header/capability/status/control fields, ESM required/optional capability fields, ESM lane 0-15 equalization-control fields for 20 GT/s and 25 GT/s, CCIX transition capability/control, and 32 GT/s link capability/control/status fields.
- `BIFPLR1_1` PCI configuration and bridge capability block: vendor/device IDs, command/status, class/revision/header/BIST, bus-number and base/limit windows, ROM/interrupt/bridge-control fields, vendor capability, PMI, PCIe capability, device/link/slot/root capabilities and controls, MSI, SSID, MSI mapping, vendor-specific enhanced capability, virtual channel capabilities/resources, device serial number, AER, secondary PCIe capability, lane error/equalization, ACS, and multicast capability/register fields through `PCIE_MC_OVERLAY_BAR0`.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time macro expansion by consumers:

1. A C source includes `nbio_7_7_0_offset.h` for register addresses and this `nbio_7_7_0_sh_mask.h` header for field layouts.
2. Code selects an address macro such as `regBIFPLR1_1_LINK_CNTL2` or `regBIFPLR0_1_LINK_STATUS_32GT`.
3. Register helper macros or inline operations combine that address with this chunk's `__SHIFT` and `_MASK` constants to pack a value, isolate a read field, or perform a read-modify-write.
4. The resulting MMIO/SMN operation observes or programs PCIe link, error, capability, lane, power, MSI, bridge, ACS, or multicast state.

Wrong constants here alter runtime behavior indirectly. A bad shift places a value in the wrong bit range, a bad mask can clear or preserve unrelated bits, and a wrong register prefix can break token-pasted accessors or silently target a neighboring generated field if a similar macro exists.

## State And Data Effects

This header does not mutate software or hardware state by itself. It describes the layout of mutable hardware state for PCIe root-port and bridge-facing registers.

Observable/status-oriented state includes TLP header/prefix logs, ESM capability/status, data-link feature status, 16 GT/s and 32 GT/s link status, local/RTM parity mismatch status, lane margining status and error counts, CCIX/ESM status, PCI command/status and bridge secondary status, PCIe device/link/slot/root status, MSI capability fields, virtual-channel status, AER error status/header logs/source IDs, lane error status, ACS capability, and multicast receive/block/overlay registers.

Control-oriented state includes ESM control, 16 GT/s and 32 GT/s link control, lane equalization controls, margining lane controls, CCIX ESM and transition controls, PCI command bits, bridge windows and controls, PMI status/control, PCIe device/link/slot/root controls, MSI control/data/address fields, virtual-channel resource controls, AER masks/severity/root-error command, secondary PCIe link control, lane equalization controls, ACS control, and multicast control/address/overlay fields.

The repeated lane groups are structurally important. Lane 0-15 equalization and margining macros use the same field shapes under different lane-indexed register prefixes. Consumers must still know the negotiated link width, active-lane mapping, and safe sequencing from code or hardware documentation outside this header.

## Dependencies

- The direct include site found in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes both `nbio/nbio_7_7_0_offset.h` and this `nbio/nbio_7_7_0_sh_mask.h`.
- Register address and base-index definitions for this chunk's fields are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`. Visible examples include `BIFPLR0_1_PCIE_ESM_*` at base index 5 and `BIFPLR1_1_PCIE_ACS_*` / `BIFPLR1_1_PCIE_MC_*` at base index 5.
- Runtime access depends on AMDGPU NBIO register helpers and hardware accessors in the NBIO 7.7 implementation, not on logic in this generated header.
- Similar generated NBIO revisions, such as `nbio_7_0_*` and `nbio_7_2_0_*`, define related register families. They are useful for pattern comparison but should not be treated as interchangeable because addresses, prefixes, and field availability differ by ASIC/NBIO revision.
- Semantic validation requires the register database or generator source for NBIO 7.7.0. This chunk alone cannot prove access type, reset value, sticky/write-clear behavior, reserved-bit rules, or legal values for multi-bit fields.

## Risks And Invariants

- Numeric fidelity is the core invariant. These constants are hardware ABI data, so a one-bit shift or mask error can silently corrupt PCIe/NBIO register programming.
- Most fields should appear as a matched `__SHIFT` and `_MASK` pair with identical register and field prefixes. This line range intentionally violates that expectation at both boundaries because it starts inside `BIFPLR0_1_PCIE_RP_PIO_EXCEPTION` and ends before `BIFPLR1_1_PCIE_MC_OVERLAY_BAR1` fields.
- Register prefixes encode topology and block identity. Mixing `BIFPLR0_1` and `BIFPLR1_1`, or copying between lane-indexed groups, can compile cleanly while programming the wrong port, root-port instance, or lane.
- Capability-list fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR` are generic PCIe extended-capability layout fields. Consumers should not infer device-specific behavior from these macros alone.
- Error-handling fields are risk-sensitive. RP PIO exception/log fields, AER uncorrectable/correctable status/mask/severity fields, root-error command/status fields, and ACS controls can affect fault reporting, isolation, interrupt behavior, and peer-to-peer traffic handling.
- Link-training and signal-integrity fields are risk-sensitive. ESM, 16 GT/s/32 GT/s link controls, lane equalization, margining controls, CCIX/ESM controls, and lane status fields may affect link stability or training progress if used out of sequence.
- Bridge/resource fields are risk-sensitive. Base/limit windows, command bits, bus-number fields, ROM base address, multicast address/block/overlay controls, and virtual-channel resource controls influence decode and routing behavior.
- Status and control fields use the same macro style. Callers must learn from external documentation whether a field is read-only, read/write, write-one-to-clear, sticky, self-clearing, or reserved.
- The file is generated and very large. Manual edits are brittle and can diverge from the paired offset/default headers or the silicon register database.

## Unresolved Cross-Chunk References

- Lines before 87377 contain the beginning of `BIFPLR0_1_PCIE_RP_PIO_EXCEPTION`, including its register comment, shift macros, and the earlier CFG/IO masks. This chunk only contains the final memory-related masks for that register.
- Lines after 89802 contain the `BIFPLR1_1_PCIE_MC_OVERLAY_BAR1__MC_OVERLAY_BAR_1__SHIFT` and `_MASK` macros, followed by `BIFPLR1_1_PCIE_L1_PM_SUB_CAP_LIST` and later L1 PM substate fields.
- Offset/address definitions, base indices, and any default values are outside this chunk, primarily in `nbio_7_7_0_offset.h` and any generated default headers for this ASIC family.
- Runtime programming sequences for ESM, data-link feature handling, 16 GT/s and 32 GT/s link setup, lane margining, CCIX transition, PCI bridge/resource setup, MSI, AER, secondary PCIe capabilities, ACS, and multicast are implemented outside this generated header.
- Access permissions, reset values, sticky/write-clear behavior, reserved-bit policy, and legal enumerations for multi-bit fields are not visible in this chunk.
