# Chunk Research: chunk_9a02ac17a7df_0029

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 68568-70901

## Scope

This chunk is a generated-style register field map for AMD NBIO 7.0 PCIe/BIF port register masks. It contains preprocessor constants only: 2,183 `#define` entries and 147 register/address-block comments across 2,334 lines. Every macro in the chunk follows the local `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` naming pattern; no functions, structs, enums, inline code, or include directives appear in this range.

The range begins in the middle of the `BIFP2_PCIEP_ERROR_INJECT_TRANSACTION` register definition and ends in the middle of the `BIFP4_PCIEP_NAK_COUNTER` register definition. Those partial boundary registers require neighboring chunks for complete per-register coverage.

## APIs And Constants

The exported surface is a set of C preprocessor macros consumed by AMDGPU/NBIO code that reads, writes, or composes hardware register fields. The macros encode bit positions and bit masks for PCIe port instances:

- `BIFP2_*`: continuation of the BIFP2 PCIe port register field map, focused mostly on link-control and link-management registers.
- `BIFP3_*`: complete-looking BIFP3 address block `nbio_pcie0_bifp3_pciedir_p`, including port, TX, RX, flow-control, error, link-control, link-management, strap, hotplug, ECC, and performance counter fields.
- `BIFP4_*`: beginning of BIFP4 address block `nbio_pcie0_bifp4_pciedir_p`, covering the early port/TX/RX/error/error-injection registers through the start of `BIFP4_PCIEP_NAK_COUNTER`.

Major register families visible in this chunk:

- Error injection and counters: `*_PCIEP_ERROR_INJECT_PHYSICAL`, `*_PCIEP_ERROR_INJECT_TRANSACTION`, `*_PCIEP_NAK_COUNTER`, `*_PCIE_ERR_CNTL`.
- Link control and training: `*_PCIE_LC_CNTL`, `*_PCIE_LC_TRAINING_CNTL`, `*_PCIE_LC_LINK_WIDTH_CNTL`, `*_PCIE_LC_N_FTS_CNTL`, `*_PCIE_LC_SPEED_CNTL`, `*_PCIE_LC_CNTL2` through `*_PCIE_LC_CNTL7`.
- Link state and management: `*_PCIE_LC_STATE0` through `*_STATE5`, `*_PCIE_LINK_MANAGEMENT_STATUS`, `*_MASK`, `*_CNTL`, and `*_CNTL2`.
- PCIe power/ASPM/L1 substate controls: `*_PCIE_LC_L1_PM_SUBSTATE`, `*_PCIE_LC_L1_PM_SUBSTATE2`, plus ASPM and L1 fields in LC registers.
- TX path registers: `*_PCIE_TX_CNTL`, requester ID, sequence/replay, ACK latency, advertised/init credits, and FCU thresholds.
- RX path registers: `*_PCIE_RX_CNTL`, expected sequence, vendor-specific status, RX CNTL3, and allocated posted/non-posted/completion credits.
- Strap and platform/hotplug registers: `*_PCIEP_STRAP_LC`, `*_PCIEP_STRAP_MISC`, `*_PCIEP_HPGI_PRIVATE`, `*_PCIEP_HPGI`, `*_PCIEP_HCNT_DESCRIPTOR`.
- Miscellaneous status/control: reserved/scratch registers, port controls, lane status, BCH ECC control, TXCLK performance counter.

These constants are not callable APIs, but they are API-like compile-time names: downstream C code can use them with register access helpers, bitfield macros, or manual shift/mask operations.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time symbols only.

The implied operational flow is external: driver code selects a register address from companion NBIO register headers, then uses this header's `__SHIFT` and `_MASK` values to extract, clear, set, or test specific hardware fields. Status fields such as `LINK_SPEED_UPDATE`, `POWER_DOWN_COMMAND_COMPLETE`, `LC_SPEED_CHANGE_ATTEMPT_FAILED`, `HPGI_*_STATUS`, and NAK counters are passive readback points. Control fields such as `LC_RESET_LINK`, `LC_INITIATE_LINK_SPEED_CHANGE`, `LC_RECONFIG_NOW`, `ERR_REPORTING_DIS`, error-injection bits, and hotplug interrupt enables are written by code outside this chunk.

## State

The state modeled by this range is hardware register state for PCIe BIF ports, not in-memory driver state. Important state categories include:

- Link training state: current and previous LC states, TS count behavior, equalization progress, receiver detect/recovery, link width negotiation, speed negotiation, and retry/failure status.
- Power management state: L0s/L1/L23 behavior, ASPM controls, L1 substate overrides, LTR thresholds, port powered-down state, and power-down completion events.
- Flow-control state: posted, non-posted, and completion credits for TX advertisement/init/status and RX allocation.
- Error state and debug injection: ECRC/LCRC generation/drop controls, AER header logging controls, malformed/bad TLP/DLLP injection, physical-layer injection, RX ignore flags, and completion timeout controls.
- Hotplug and platform notification state: HPGI SMI/SCI enable/status bits, presence-detect private/status fields, hotplug descriptor slot and active flags.
- Strap/static capability state: lane reversal, compliance, negotiated lane count, OBFF/LTR support, BCH ECC enable, and port ordering.

For each field, the `__SHIFT` macro gives the least-significant bit position and the `_MASK` macro gives the raw register mask. Multi-bit fields are common, for example link width, speed, power state, credits, FTS counts, equalization coefficients, thresholds, and counters.

## Dependencies

This chunk depends on external context for meaning and use:

- Companion address headers provide the actual register offsets for the names whose field masks are defined here.
- AMDGPU/NBIO register access helpers decide whether fields are read-only, write-one-to-clear, strap-derived, or safe to write during link operation.
- PCIe hardware semantics define field behavior for link training, ASPM/L1 substates, equalization, flow control, error reporting, AER, hotplug, PASID/TPH/prefix handling, and LTR.
- Adjacent generated blocks in the same file define the same register families for other BIF ports and complete the partial boundary registers.

The BIFP2, BIFP3, and BIFP4 groups are highly repetitive. BIFP3 appears as a complete port block in this range; BIFP2 is a tail block continued from earlier lines; BIFP4 is a head block continued after this range.

## Risks

- Boundary incompleteness: `BIFP2_PCIEP_ERROR_INJECT_TRANSACTION` lacks its first shift definitions in this chunk, and `BIFP4_PCIEP_NAK_COUNTER` lacks its mask definitions here. Any per-register analysis must merge with neighboring chunks.
- Generated macro drift: port blocks are expected to be structurally similar. A typo in a generated mask or shift, or an accidental mismatch between BIFP2/BIFP3/BIFP4 variants, would silently compile but cause wrong hardware bit manipulation.
- Mask-name ambiguity: registers such as `*_PCIE_LINK_MANAGEMENT_MASK` contain field names ending in `_MASK`, producing macro names like `...__LINK_SPEED_UPDATE_MASK_MASK`. This is intentional but easy for tooling or manual readers to misinterpret.
- Hardware side effects: many fields represent resets, forced retraining, error injection, hotplug notifications, or error-reporting suppression. Incorrect downstream writes could disrupt PCIe link operation or hide real errors.
- Access semantics are not visible here. This chunk does not identify read-only, write-one-to-clear, sticky status, strap-only, or reserved bits, so callers must rely on register documentation or established driver helpers.

## Unresolved Cross-Chunk References

- Lines before 68568 are needed to complete `BIFP2_PCIEP_ERROR_INJECT_TRANSACTION`, specifically the earlier transaction-layer error-injection shift fields.
- Lines before 68568 likely contain the start of the BIFP2 address block and earlier BIFP2 TX/RX/error/flow-control registers; this chunk only covers the tail of BIFP2 from transaction error injection through performance counter.
- Lines after 70901 are needed to complete `BIFP4_PCIEP_NAK_COUNTER` and continue BIFP4 with LTR, link-control, link-management, strap, hotplug, ECC, and performance-counter fields.
- Companion register-offset definitions outside `nbio_7_0_sh_mask.h` are needed to map these mask/shift constants to actual MMIO/register addresses.
- Driver call sites outside this file are needed to determine which fields are actively used by Linux AMDGPU for link training, power management, error handling, and hotplug policy.
