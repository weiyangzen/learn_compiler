# Chunk Research: chunk_fa0b6ae7cd96_0048

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 113634-115980

## Scope

This chunk is a generated AMD NBIO 7.7.0 shift/mask header slice. It contains C preprocessor constants only: register-field `#define` macros grouped by `//<register>` comments. There are no functions, structs, enums, branches, loops, inline helpers, or direct MMIO accesses in this range.

The chunk begins at the final mask line for `TRAP5_ADDRESS_HI`, continues through trap-window fields, a small secondary-bus and MCA SMN interrupt group, then enters `addressBlock: nbio_iohub_nb_rascfg_ras_cfgdec` for RAS/parity fields. It ends inside `PCIE0PortBIntNonFatal_ACTION_CONTROL`, after two visible shift definitions and before the remaining shift/mask definitions for that register.

Within the requested range there are 2,185 visible `#define` lines across 160 visible register-name groups. The exported API follows the standard generated AMD register-field pattern:

- `REGISTER__FIELD__SHIFT` gives the field's starting bit position.
- `REGISTER__FIELD_MASK` gives the bit mask for that field.
- Constants use long integer suffixes such as `0xFFFFFFFFL`, `0xFFFFFFFCL`, and packed low-bit masks.

## APIs And Data Defined

The public surface is the macro set used by AMDGPU NBIO register helpers and register tables. This chunk does not define register offsets; those are expected to come from companion NBIO offset headers.

Major visible macro families:

- `TRAP5` through `TRAP15` fields at lines 113634-113940. `TRAP5` is partial at the start; `TRAP6` through `TRAP15` are complete visible trap groups. Each trap window has fields for enable/control (`TrapNEn`, `TrapNSMUIntr`, `TrapNCrossTrigger`), low/high address match, command match (`TrapNCmd0`, `TrapNCmd1`), and corresponding address/command mask registers.
- Secondary bus bridge fields at lines 113941-114002. These include `SB_COMMAND`, bus-number/latency, IO/memory/prefetchable base-limit windows, upper prefetch/IO windows, interrupt bridge control, extended bridge control, PMI status/control, slot capabilities, root control, and device control 2.
- MCA SMN interrupt fields at lines 114003-114016. These define request address, MCM address, aperture ID, and interrupt control enable.
- RAS configuration decoder fields beginning at line 114017. `PARITY_CONTROL_0` and `PARITY_CONTROL_1` expose enable/mask selections for correctable, uncorrectable, deferred, poisoned, non-fatal, fatal, SERR, and UCP parity handling.
- `PARITY_SEVERITY_CONTROL_UNCORR_0`, `PARITY_SEVERITY_CONTROL_CORR_0`, and `PARITY_SEVERITY_CONTROL_UCP_0` at lines 114036-114098. These map individual parity-error classes or groups to packed severity fields.
- `RAS_GLOBAL_STATUS_LO` and `RAS_GLOBAL_STATUS_HI` at lines 114099-114168. These expose global status bits for error events, parity severities, software and PCIe notification classes, and per-port PCIe error classes.
- `PARITY_ERROR_STATUS_UNCORR_GRP0` through `GRP7`, `PARITY_ERROR_STATUS_CORR_GRP0` through `GRP7`, and `PARITY_ERROR_STATUS_UCP_GRP0` through `GRP7` at lines 114169-115768. Each group has a repeated 32-bit set of status bits named `ErrEvent0` through `ErrEvent31`.
- `PARITY_COUNTER_CORR_GRP0` through `GRP7` and `PARITY_COUNTER_UCP_GRP0` through `GRP7` at lines 115209-115808. These provide a `ThresholdCounter` field plus a `ResetEn` bit for each group.
- `MISC_SEVERITY_CONTROL`, `MISC_RAS_CONTROL`, `RAS_SCRATCH_0`, and `RAS_SCRATCH_1` at lines 115809-115842. These expose severity selection, NMI/SCI/SMI/sync-flood/link-disable output routing, and full-width scratch registers.
- Action-control registers at lines 115843-115980. `ErrEvent`, `ParitySerr`, `ParityFatal`, `ParityNonFatal`, `ParityCorr`, and PCIe0 Port A action controls share the same fields: `APML_ERR_En`, `IntrGenSel`, `LinkDis_En`, and `SyncFlood_En`. The visible Port B action controls begin with `PCIE0PortBSerr_ACTION_CONTROL`, `PCIE0PortBIntFatal_ACTION_CONTROL`, and the start of `PCIE0PortBIntNonFatal_ACTION_CONTROL`.

## Control Flow

There is no executable control flow. The logical ordering is declarative and follows hardware register layout:

1. Continue trap comparator definitions from the prior chunk.
2. Complete additional trap windows through trap 15.
3. Define bridge-style secondary-bus configuration fields.
4. Define MCA-to-SMN interrupt routing fields.
5. Enter the NBIO RAS configuration decoder block.
6. Define parity enable, severity, status, counter, miscellaneous RAS control, scratch, and action-control fields.

Runtime control flow exists only in consumers that include this header, combine these masks and shifts with address macros, and perform read/modify/write or field extraction operations.

## State Model

This chunk describes packed hardware register state, not software-owned mutable state.

Key state categories represented here:

- Trap comparator state: per-trap enablement, SMU interrupt generation, cross-trigger routing, address match values, command match values, and address/command masks.
- Bridge configuration state: command bits, bus numbering, latency, IO/memory aperture windows, bridge interrupt control, extended bridge flags, PMI status/control, slot capability, root control, and device control 2 bits.
- MCA SMN interrupt state: request/MCM addresses, aperture ID, and interrupt enable.
- RAS parity policy state: global enable controls and severity mapping for correctable, uncorrectable, deferred, poisoned, non-fatal, fatal, SERR, and UCP error categories.
- RAS status state: global event bits plus repeated per-group parity status bits for uncorrectable, correctable, and UCP groups.
- RAS counter state: threshold counters and reset enables for correctable and UCP parity groups.
- RAS routing/action state: NMI/SCI/SMI/sync-flood/link-disable routing and per-error action controls for APML error reporting, interrupt-generation selection, link disablement, and sync flood.

The names distinguish status-style fields from control-style fields, but the header does not encode read/write permissions, reset values, write-one-to-clear behavior, or legal values.

## Dependencies And Integration

- The only direct preprocessor dependency is that this file be included by C code that needs NBIO 7.7.0 field masks and shifts.
- In-tree usage of this exact header is visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes `nbio/nbio_7_7_0_sh_mask.h`.
- Companion generated headers are needed for register addresses and instances. This chunk only provides field positions and masks.
- Runtime access depends on AMDGPU register-access helpers that apply the generated `SHIFT` and `MASK` values consistently.
- Hardware documentation or the generator database remains the authority for access permissions, side effects, reset values, and valid enumerations.

## Risks And Invariants

- Numeric fidelity is the core invariant. A wrong mask or shift can corrupt adjacent hardware bits while still compiling cleanly.
- The chunk starts and ends inside register groups, so local completeness checks would falsely report missing fields unless neighboring chunks are considered.
- Trap fields are highly repetitive by trap number. Copy/paste or generator defects could silently target the wrong trap window, address half, command half, or mask register.
- Address-low fields and address-low-mask fields begin at shift `0x2` with mask `0xFFFFFFFCL`, implying low two address bits are not part of the match value. Consumers must not assume byte-granular matching from these macros alone.
- RAS status groups expose many nearly identical `ErrEventN` fields across uncorrectable, correctable, and UCP groups. Code that token-pastes group names must keep the severity class and group index aligned.
- Action-control registers reuse the same field layout across many error classes and PCIe ports. Confusing SERR, fatal, non-fatal, corrected, internal, external, parity, Port A, and Port B variants would route the wrong error response.
- Reserved or undocumented bits are not semantically protected by this header. External code must preserve unrelated bits during read-modify-write unless documentation permits full writes.
- Counter reset enable fields sit at bit 31 while counters occupy low 16 bits. Callers need to avoid treating the register as a plain numeric counter without considering the reset bit.

## Unresolved Cross-Chunk References

- Lines before 113634 contain the rest of `TRAP5_ADDRESS_HI` context and earlier `TRAP5_CONTROL0`/address-low definitions. This chunk begins with only `TRAP5_ADDRESS_HI__Trap5AddrHi_MASK`.
- Later lines after 115980 contain the rest of `PCIE0PortBIntNonFatal_ACTION_CONTROL`, including `LinkDis_En`, `SyncFlood_En`, and the masks for the visible fields. Additional Port B and later PCIe action-control registers likely continue after this range.
- Register address macros, include guards, generated-file metadata, and the complete NBIO 7.7.0 register map are outside this chunk.
- The actual programming sequences for trap setup, MCA SMN interrupts, parity severity policy, status clearing, counter reset, and RAS action routing must be resolved from driver source chunks such as `nbio_v7_7.c` and related NBIO/RAS code.
- Access semantics for status and clear-like RAS registers are not visible here; hardware documentation or consuming code is needed to distinguish read-only status, sticky status, write-one-to-clear, and read-modify-write controls.
