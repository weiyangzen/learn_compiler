# Chunk Research: chunk_5001b891e571_0032

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 75650-78302

## Scope

This chunk is a middle slice of the generated NBIO 7.0 register shift/mask header. It is data-only C preprocessor content: the range defines `*_SHIFT` and `*_MASK` constants for NBIO/IOHC PCIe shadow configuration, miscellaneous northbridge/IOHC controls, trap machinery, SB bridge configuration, and the beginning of SION QoS/credit scheduling registers.

The requested range starts inside the `NB_PCIE0SHADOW0` bridge-window definitions and ends inside the `IOHC_SION_S1_Client4_WrRsp_TimeSlot_Lower` group, so it is not a standalone logical block. It contains 2,079 visible `#define` lines: 1,039 shift definitions and 1,156 mask definitions. The count differs because some shifted fields are partly outside the requested range and because register names that include `MASK` also define field-mask macros.

## APIs And Data Defined

- The public API surface is generated macro constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The macros describe bit positions and masks only; register offsets live in the matching NBIO 7.0 offset header.
- `NB_PCIE0SHADOW0` continues from a previous chunk with bridge I/O base/limit, memory base/limit, prefetchable memory, IRQ bridge control, port 80 decode, PMI power state, slot power limit, CRS software visibility, and ARI forwarding fields.
- Complete repeated PCIe-shadow bridge groups are visible for `NB_PCIE0SHADOW1` through `NB_PCIE0SHADOW6` and `NB_NBIF1SHADOW0` through `NB_NBIF1SHADOW1`. Each instance has the same bridge command, bus-number, I/O, memory, prefetchable, interrupt/VGA/ISA, power, slot, CRS, and ARI field layout.
- `FASTREG_APERTURE` defines lower aperture address/control fields before the main miscellaneous block starts.
- The `nbio_iohub_nb_misc_misc_cfgdec` block defines NB/IOHC control fields: hardware-init write lock, spare registers, revision ID, reference clock mode, PCIe CRS delay/limit counts, P2P reset behavior, IOMMU disable, bus number controls, AER compliance, MMIO base/limit, TOM2/TOM3 DRAM windows, SB location, LCLK clock-gating soft overrides, performance event selection and counters, programmable device remap for PBr0-PBr8, software NMI/SMI/SCI/GIC status, interrupt EOI, sync flood controls, pin/intr controls, dropped DMA status, and CAM target/data registers.
- DMA dropped-log registers for posted and non-posted traffic expose 32 independent one-bit fields per lower/upper register.
- PCIe VDM and stall-control registers define VDM enable/port/ID routing fields and per-crossbar-port stall controls.
- Base address registers define low/high split fields for PSP, SMU, IOAPIC, FASTREG, FASTREGCNTL, and SMMU address windows.
- Trap request/response definitions cover live request status, address, command, attributes, data strobes, 16 request data words, response trigger/status, 16 response data words, and 16 programmable trap comparators (`TRAP0` through `TRAP15`) with enable, SMU interrupt, cross-trigger, address, command, and mask fields.
- Decode override and bypass controls define per-client request decode, response decode, response pass-posted-write, userbit bypass, and SMN master status fields.
- `SB_*` bridge definitions mirror the PCIe shadow bridge layout for command, bus numbering, I/O/memory/preferable windows, IRQ bridge control, PMI power state, slot capability, CRS visibility, and ARI forwarding.
- QoS definitions include `IOHC_QOS_CONTROL` virtual-channel priorities, `USB_QoS_CNTL` unit ID priorities/enables, and SION scheduling tables for clients 0 through 4. The SION entries are mostly full-width 32-bit lower/upper masks for request, read-response, write-response burst targets, timeslots, and credit-pool allocations.

## Control Flow

There is no runtime control flow in this chunk. It contributes compile-time constants consumed by NBIO register access code.

Typical consuming flow is:

1. NBIO/IOHC code includes `nbio_7_0_sh_mask.h` with the matching `nbio_7_0_offset.h`.
2. Register helper macros paste a register and field name into `REG__FIELD_MASK` and `REG__FIELD__SHIFT`.
3. Callers read, write, or update a hardware register using the offset macro plus these field masks/shifts.
4. Hardware state changes according to the targeted field: PCI bridge decode windows, IOMMU and bus configuration, clocks, interrupts, trap filters, address windows, or QoS scheduling.

Bad values in this chunk do not alter C control flow directly, but they can make later register update helpers preserve, clear, or set the wrong hardware bits.

## State And Data Effects

- The chunk itself has no mutable C state and performs no reads or writes.
- Its constants are compile-time metadata for hardware register fields.
- Consumers can affect PCIe bridge command state (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`), bridge window programming, VGA/ISA decode, CRS visibility, ARI forwarding, IOMMU disable, P2P behavior, DRAM/MMIO aperture limits, clock-gating overrides, interrupt signaling/EOI, sync flood status, CAM programming, DMA dropped-log status, and trap request/response state.
- The trap definitions describe both observation state (`TRAP_STATUS`, `TRAP_REQUEST*`, `TRAP_RESPONSE*`) and programmable comparator state (`TRAP0`-`TRAP15` controls, addresses, commands, and masks).
- The SION QoS fields are modeled as full 32-bit lower/upper words. Consumers likely treat these as packed scheduler bitmaps or credit quantities rather than named subfields.

## Dependencies

- The matching offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`; without that file these masks cannot identify absolute registers.
- Consumers normally depend on AMDGPU/NBIO register helper macros that combine an offset with `*_MASK` and `*_SHIFT` constants for masked read-modify-write operations.
- The generated macro naming convention is itself a dependency: call sites use token pasting and expect exact register/field spelling.
- Neighbor chunks in this same header provide the start of `NB_PCIE0SHADOW0`, the continuation of SION client 4 and later clients, and the closing header structure.
- Hardware semantics come from the NBIO 7.0 register specification or generator input, not from executable code in this header.

## Risks And Invariants

- The primary invariant is exact bitfield fidelity. A wrong mask or shift can silently program a different hardware bit while still compiling cleanly.
- Shift/mask pairs must stay consistent: each `FIELD__SHIFT` should match the bit position implied by `FIELD_MASK`.
- Repeated shadow bridge blocks are intentionally near-identical across instances. Copy/paste or generator errors that substitute the wrong instance prefix would compile but target the wrong symbolic register.
- The chunk starts and ends mid-block. Local completeness checks will see partial groups for `NB_PCIE0SHADOW0` and `IOHC_SION_S1_Client4_WrRsp_TimeSlot_Lower`; that is a chunking artifact, not necessarily a source defect.
- Some masks are 16-bit-style bridge masks such as `0x0001L`, while many IOHC tables use full `0xFFFFFFFFL` masks. Width-preserving suffixes and leading zeros matter for generated consistency and readability.
- Status fields with names like `RW1C`, dropped DMA logs, EOI bits, and trap response triggers may have write-one-to-clear or write-trigger behavior in hardware. Generic read-modify-write code must know those semantics outside this header.
- The SION full-word lower/upper fields are opaque in this chunk; changing them as ordinary scalar values risks corrupting packed scheduler or credit encodings.

## Unresolved Cross-Chunk References

- The beginning of `NB_PCIE0SHADOW0_COMMAND`, bus-number, I/O, memory, and prefetchable definitions is before line 75650.
- The remainder of `IOHC_SION_S1_Client4_WrRsp_TimeSlot_Lower`, `IOHC_SION_S1_Client4_WrRsp_TimeSlot_Upper`, client 4 credit allocations, and later SION clients continue after line 78302.
- Absolute register addresses and address-block boundaries require `nbio_7_0_offset.h`.
- The actual NBIO programming paths, register access helpers, and any trap/QoS configuration logic are outside this generated header.
- The generator or register database that proves these masks and shifts is not visible in this chunk.
