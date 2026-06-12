# Chunk Research: chunk_fd8b960089aa_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 39279-41655

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for RCC strap and RCC decode register fields. There are no functions, structs, calls, branches, loops, allocations, locks, or direct register reads/writes in this range.

The range starts in the middle of `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` mask definitions, covers the rest of the `nbio_nbif0_rcc_strap_rcc_strap_internal` address block visible here, and crosses at line 41641 into `nbio_nbif0_rcc_dev0_RCCPORTDEC`. It ends inside the `RCC_DEV0_2_RCC_BUS_CNTL` field definitions.

## Exported APIs and Macro Families

- The public API is the macro namespace. Each hardware field is represented as a shift macro and a mask macro, for example `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` through `RCC_STRAP2_RCC_DEV0_PORT_STRAP13` define Dev0 downstream/root-port strap fields. Visible fields include PCIe error reporting, extended format/tag support, VC count, Gen2/Gen3/Gen4/Gen5 capability and compliance, L0s/L1 latency encodings, link bandwidth notification, LTR, max payload, MSI, completion timeout, OBFF, equalization presets for 8/16/32 GT links, power-management support, atomic routing, ACS, MSI map, SSID, CRS, RTM presence detection, 10-bit tags, target link speed, port/bus/device/function numbering, power-budget data, vendor ID, modified TS/precode fields, and AER ECRC flags.
- `RCC_DEV1_PORT_STRAP0` through `RCC_DEV1_PORT_STRAP13` and `RCC_DEV2_PORT_STRAP0` through `RCC_DEV2_PORT_STRAP13` repeat the port-strap layout for Dev1 and Dev2, without the `RCC_STRAP2_` prefix in the register macro names. They expose the same categories of PCIe capability, identity, latency, equalization, ACS, atomic, power-budget, and target-speed strap state for additional RCC devices.
- `RCC_STRAP2_RCC_BIF_STRAP0` through `RCC_STRAP2_RCC_BIF_STRAP6` define broader BIF/NBIF strap fields. These cover Gen3/Gen4/Gen5 disable/kill pins, VGA and ROM straps, memory aperture sizing, PX capability, MSI first-BE behavior, error-ignore controls, PME compliance, fuse/ROM strap validity, write disable, margining readiness/software mode, SWUS aperture settings, HW/SW revision low bits, link-reset behavior, DLF/16GT/32GT enablement, power/interlock behavior, indirect-access disable controls, LTR/ASPM handling, power-brake timers, VLINK timers, SMN error response controls, emergency power reduction, and register protection disable.
- `RCC_STRAP2_RCC_DEV0_EPF0_STRAP0` through `RCC_STRAP2_RCC_DEV0_EPF0_STRAP18` define endpoint-function straps for Dev0 function 0. They include device/revision identity, function enable, legacy type, D1/D2 support, subsystem IDs, PASID/AER/ACS/VC/MSI/MSI-X/DPA capabilities, poisoned advisory nonfatal, power enable, function-level reset, PME support, interrupt pin, auxiliary power, aperture enable/prefetchability/type/size, class code, vendor ID, VF BAR sizing, GPU IOV BAR mapping and counts, and dummy function controls.
- `RCC_STRAP2_RCC_DEV0_EPF1_STRAP0` through `RCC_STRAP2_RCC_DEV0_EPF1_STRAP7` define the same endpoint-function strap categories for Dev0 function 1, including PASID, AER, ACS, MSI/MSI-X, DPA, VC, FLR, PME, interrupt pin, aperture controls, ATS, and virtual-function count.
- `RCC_DEV0_EPF2_STRAP*` through `RCC_DEV0_EPF7_STRAP*` define endpoint-function straps for Dev0 functions 2-7. The visible subsets vary by function, but they generally include identity, capability enables, interrupt/MSI/MSI-X, FLR/PME/aux-power, aperture enables and prefetchability, class code, vendor ID, and sparse placeholder comment blocks for unpopulated straps.
- `RCC_DEV1_EPF0_STRAP*` and `RCC_DEV1_EPF1_STRAP*` provide endpoint-function straps for Dev1 functions 0-1, while `RCC_DEV1_EPF2_STRAP*` through `RCC_DEV1_EPF5_STRAP*` appear as comment-only placeholders in this line range.
- `RCC_DEV2_EPF0_STRAP*` through `RCC_DEV2_EPF2_STRAP*` provide endpoint-function straps for Dev2 functions 0-2, with similar identity, PASID/AER/ACS/DPA/VC/MSI/MSI-X, power, FLR/PME, aperture, class-code, and vendor-ID fields.
- `RCC_DEV0_2_RCC_VDM_SUPPORT` begins the next address block and exposes VDM routing/support bits for MCTP, AMPTP, other VDM traffic, route-to-root-complex checks, and broadcast routing checks in RC mode.
- `RCC_DEV0_2_RCC_BUS_CNTL` starts at the end of the chunk. Only early shift definitions are fully visible in this range, including PMI I/O/memory/bus-master disable controls, upstream/downstream PMI disable variants, root error logging, host poisoned completion logging, downstream completion-abort/unsupported-request error signaling controls, and private payload/read-request sizing fields.

## Control Flow and Programming Model

This chunk has no executable control flow. The programming model is encoded by the naming convention:

- Driver code can compose a register value by shifting a field value by its `__SHIFT` constant and masking with the corresponding `_MASK` constant.
- Driver code can extract a field by masking a register value and shifting it back by the paired `__SHIFT` value.
- Port strap fields are likely consumed during early NBIO/RCC configuration or hardware initialization to advertise PCIe root/downstream-port capabilities, link-speed support, link latency, error handling, ACS/ARI/ATS/PASID-related behavior, and power-management features.
- Endpoint-function strap fields are likely consumed when constructing PCI configuration-space behavior for physical functions and virtualized endpoint functions.
- BIF strap fields define global NBIF/RCC behavior that affects link generation availability, aperture behavior, error filtering, power/link reset interlocks, register protection, and SMN response behavior.
- The `RCC_DEV0_2_*` decode registers imply a different runtime control surface from the strap block, but this chunk only reaches the first VDM support register and the beginning of bus-control fields.

## State Represented

The macros describe hardware bit layout, not software-owned state. Visible state categories include:

- PCIe capability strap state: Gen2/Gen3/Gen4/Gen5 support, target link speed, max link width, max payload, 8/16/32 GT equalization presets, no-equalization-needed support, transmitter precoding, modified TS support, L0s/L1 latency encodings, LTR, OBFF, DLF, 10-bit tags, RTM presence, CRS, VC, ARI, ATS, PASID, ACS, atomic operations, MSI/MSI-X, DPA, AER, ECRC, DSN, and PME.
- PCI identity strap state: device IDs, vendor IDs, subsystem IDs, class-code bytes, revision IDs, root-port bus/device/function numbering, endpoint-function enables, legacy device-type flags, interrupt pins, and auxiliary-power support.
- Power and aperture strap state: power-budget data bytes, D1/D2 support, power enable, power management support, slot/power support, emergency power reduction, power-brake debounce/status timers, aperture enables, aperture prefetchability/type/size fields, SWUS aperture behavior, VF BAR sizing, and IOV BAR mapping/count controls.
- Error and isolation state: poisoned advisory nonfatal behavior, completion abort/unsupported-request controls, SMN error-status mask enables, internal error enable, ECRC generation/checking, ACS subfeatures, endpoint/message/payload/TC error-ignore controls, register protection disable, and root/host error logging controls in the partially visible bus-control register.
- Virtualization and function topology state: per-device and per-function strap families for Dev0-Dev2, multiple endpoint functions per device, VF count/bar sizing controls, dummy function enables, MSI map, SSID, and GPU IOV aperture mapping.
- VDM/RCC decode state at the chunk tail: MCTP/AMPTP/other VDM support and route-check behavior for Dev0_2, plus the first bus-control disable/logging/sizing fields.

## Dependencies and Consumers

This header slice depends only on C preprocessor inclusion and AMD's generated ASIC register naming convention. It must be paired with companion NBIO 7.7.0 offset/base-index headers that define the actual register addresses for the named strap and RCCPORTDEC registers.

Expected consumers are AMDGPU NBIO, PCIe, SR-IOV/virtualization, power-management, and register-access code that combine register offsets with these masks and shifts. This chunk does not define reset defaults, legal enumerated values, access permissions, write-one-to-clear behavior, fuse/ROM strap precedence, lock ordering, power sequencing, polling timeouts, or whether a field is read-only, write-only, sticky, side-effecting, PF-only, VF-visible, or sampled only at reset.

## Risks

- The chunk starts mid-register. Only the tail of `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` is visible; earlier shift definitions and the register comment are in the previous chunk.
- The chunk ends mid-register. `RCC_DEV0_2_RCC_BUS_CNTL` has only shift definitions through `PRIV_MAX_READ_REQUEST_SIZE`; its masks and any later fields continue after line 41655.
- The address-block transition at line 41641 is important. The preceding `RCC_STRAP2_*` and `RCC_DEV*_STRAP*` macros describe strap bit layouts, while the following `RCC_DEV0_2_*` macros describe RCCPORTDEC runtime/decode registers.
- Similar register families are repeated across Dev0, Dev1, Dev2, and endpoint functions F0-F7, but not every function exposes an identical subset. Code generation or manual use that assumes uniform function layouts can reference nonexistent or semantically different fields.
- Some names differ by prefix even when the layout is parallel, for example `RCC_STRAP2_RCC_DEV0_PORT_STRAP*` versus `RCC_DEV1_PORT_STRAP*` and `RCC_DEV2_PORT_STRAP*`. Consumers must use the exact ASIC-specific macro name for the target register.
- Many fields control PCIe capability advertisement, link speed/equalization, BAR/aperture decode, SR-IOV/IOV topology, ACS/PASID/ATS, MSI/MSI-X, and error reporting. Incorrect masks or shifts can corrupt adjacent fields and produce link-training failures, wrong PCI configuration-space exposure, broken VF aperture sizing, or misreported isolation/error capabilities.
- High-bit masks such as `0x80000000L` and wide masks such as `0xFFFF0000L` are `L`-suffixed constants. Downstream code should treat them as unsigned register bitfields to avoid signedness surprises on platforms where `long` handling matters.
- Placeholder comment-only blocks, especially for some Dev1 endpoint functions, indicate absent generated fields in this range. A merged report should distinguish intentionally empty generated blocks from missing research coverage.

## Unresolved Cross-Chunk References

- Lines before 39279 are required to reconstruct the full `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` block and the start of the `nbio_nbif0_rcc_strap_rcc_strap_internal` address block.
- Lines after 41655 are required to complete `RCC_DEV0_2_RCC_BUS_CNTL` masks and any remaining fields in the `nbio_nbif0_rcc_dev0_RCCPORTDEC` address block.
- Companion NBIO 7.7.0 offset/base-index headers are required to map these shift/mask macros to concrete register offsets and instances.
- Driver sources outside this generated header are required to determine which strap fields are read by software versus sampled by hardware only, valid value encodings, reset defaults, fuse/ROM override precedence, PF/VF visibility, and required sequencing for link, power, SR-IOV, ACS/PASID/ATS, AER, VDM, and RCC bus-control programming.
