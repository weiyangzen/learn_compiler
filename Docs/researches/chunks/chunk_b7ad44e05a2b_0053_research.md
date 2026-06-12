# Chunk Research: chunk_b7ad44e05a2b_0053

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 125644-128040

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register bitfield mask header slice. It contains C preprocessor constants only: register field `__SHIFT` definitions and `_MASK` definitions grouped by generated `//<register>` comments. There are no functions, structs, enums, variables, branches, loops, or direct register accesses in this line range.

The slice covers 2,397 source lines, including 2,181 `#define` lines: 1,090 shift constants and 1,091 mask constants. It starts in the tail masks for `BIFPLR2_2_PCIE_ESM_CAP_5`, continues through the end of the visible `BIFPLR2_2` 16 GT/s and 32 GT/s link capability/status groups, covers a large complete `addressBlock: nbio_pcie0_bifplr3_cfgdecp` block, then begins `addressBlock: nbio_pcie0_bifplr4_cfgdecp` and ends partway through `BIFPLR4_2_DEVICE_CNTL`.

## APIs And Macro Surface

The exported API surface is a flat macro namespace consumed by AMDGPU register access code and generated register helpers:

- `BIFPLR2_2_<REGISTER>__<FIELD>__SHIFT` and `BIFPLR2_2_<REGISTER>__<FIELD>_MASK` describe the tail of a PCIe root-port/bridge function's ESM and high-speed link fields.
- `BIFPLR3_2_<REGISTER>__<FIELD>__SHIFT` and `BIFPLR3_2_<REGISTER>__<FIELD>_MASK` define the full visible field map for the `nbio_pcie0_bifplr3_cfgdecp` address block.
- `BIFPLR4_2_<REGISTER>__<FIELD>__SHIFT` and `BIFPLR4_2_<REGISTER>__<FIELD>_MASK` define the beginning of the corresponding `nbio_pcie0_bifplr4_cfgdecp` address block.
- `//BIFPLR*` comments name the register whose fields follow. `// addressBlock:` comments identify generated hardware address-block boundaries but do not emit C symbols.

The `BIFPLR2_2` portion includes:

- Tail `BIFPLR2_2_PCIE_ESM_CAP_5` masks for `ESM_21P0G` through `ESM_21P9G`; the register marker and earlier fields are outside the chunk.
- Complete `BIFPLR2_2_PCIE_ESM_CAP_6` and `BIFPLR2_2_PCIE_ESM_CAP_7` field maps, covering ESM data-rate/precision capability bits from `22P0G` through `28P0G`.
- `BIFPLR2_2_LINK_CAP_16GT`, `LINK_CNTL_16GT`, `LINK_STATUS_16GT`, `LINK_CAP_32GT`, `LINK_CNTL_32GT`, and `LINK_STATUS_32GT` masks/shifts for PCIe high-speed equalization, modified TS modes, precoding, and no-equalization-needed status.

The `BIFPLR3_2` portion is the main body of the chunk. It starts at `nbio_pcie0_bifplr3_cfgdecp` and includes:

- Basic PCI configuration identity/control/status fields: vendor/device ID, command/status, revision/class codes, cache/latency/header/BIST, bridge bus numbering, I/O and memory windows, prefetchable windows, capability pointer, interrupt line/pin, and bridge control.
- Power Management Interface capability and status/control fields for power state, PME, data select/scale, B2/B3 support, bus power, and PMI data.
- PCIe capability groups for device, link, slot, root, and version 2 registers, including payload/read request sizing, error enables/status bits, link speed/width and training controls, slot hotplug/presence/interlock/power indicators, PME/root error status, and autonomous bandwidth-related fields.
- MSI, SSID, MSI-map, vendor-specific, virtual-channel, VC0/VC1 resource, and device-serial-number capability fields.
- Advanced Error Reporting fields: uncorrectable/correctable error status, masks, severities, AER control, header logs, root error command/status, error source ID, and TLP prefix logs.
- PCIe secondary enhanced capability fields: link control 3, lane error status, and per-lane equalization control registers for lanes 0-15.
- ACS and multicast capability/control fields, including source validation, translation blocking, P2P request/completion redirect, upstream forwarding, egress control, direct translated P2P, and multicast address/blocking/overlay registers.
- L1 PM substates fields for ASPM L1.1/L1.2, PCI-PM L1.1/L1.2, common-mode restore times, LTR thresholds, T_POWER_ON scale/value, and control enables.
- Downstream Port Containment and Root Port PIO fields, including DPC trigger/reason/interlock, RP PIO status/mask/severity/system-error/exception, and PIO header/prefix logs.
- Extended Speed Mode capability fields (`PCIE_ESM_*`), including ESM headers/status/control and `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7`.
- PCIe 16 GT/s and 32 GT/s link capability/control/status fields, including equalization phase status, link equalization requests, modified TS modes, enhanced link behaviour control receipt, transmitter precoding state/request, and no-equalization-needed indications.

The `BIFPLR4_2` portion begins a new generated address block and covers the same early PCI/PCIe register pattern up to a partial `DEVICE_CNTL`:

- Basic PCI identity/control/status, revision/class, bridge window, interrupt, bridge-control, PMI, PCIe capability, and device capability fields.
- The chunk ends after only three `BIFPLR4_2_DEVICE_CNTL` masks (`CORR_ERR_EN`, `NON_FATAL_ERR_EN`, and `FATAL_ERR_EN`), so the rest of this register's masks continue in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. The only operational behavior is compile-time macro substitution. External driver code reads or writes a hardware register value, applies a `_MASK` constant to isolate or preserve bits, and applies the matching `__SHIFT` constant to pack or unpack a field.

The generated layout follows a regular pattern:

1. A register comment identifies the logical register.
2. Field `__SHIFT` macros are listed in bit-position order.
3. Matching `_MASK` macros follow in the same field order.
4. A new register comment or address-block comment starts the next group.

Runtime sequencing is implied by the PCI/PCIe hardware domains represented here, not implemented in this header. Callers may use these fields while programming bridge apertures, enabling PCI command bits, configuring PME/MSI/root-error interrupts, handling AER/DPC/RP PIO error reporting, adjusting ACS or multicast routing controls, reading slot/link status, or managing PCIe link equalization and ESM/high-speed link capability status.

## State And Data Semantics

This header owns no mutable software state. The state described by the macros lives in NBIO PCI/PCIe configuration registers for AMD GPU bridge/root-port functions.

Important state domains visible in this chunk include:

- PCI configuration identity and command/status state: vendor/device identity, class/revision, I/O and memory space enables, bus mastering, parity/SERR controls, interrupt disable, capability-list presence, and detected error bits.
- PCI bridge routing state: primary/secondary/subordinate bus numbers, I/O base/limit, memory and prefetchable memory windows, upper address pieces, and secondary status/bridge controls.
- PCIe device/link/slot/root state: payload and read request sizes, relaxed ordering, no-snoop, extended tag, link speeds and widths, retraining, slot hotplug/presence/power indicators, root error enables, PME request IDs, and bandwidth notification state.
- Power-management state: PCI power state, PME enable/status, data select/scale, bus power enable, auxiliary-current capability, and L1 PM substate capability/control fields.
- Interrupt and capability metadata: MSI address/data/control fields, subsystem ID capability, MSI map capability, vendor-specific capability headers/data, capability IDs/versions/next pointers, and device serial-number words.
- Error containment and diagnostics state: AER uncorrectable/correctable status, masks and severities, ECRC controls, AER header/TLP prefix logs, DPC trigger/reason/status/control, RP PIO masks/severity/system-error/exception selection, and PIO header/prefix logs.
- PCIe fabric feature state: virtual channels, VC arbitration tables, ACS controls, multicast address/blocking/overlay controls, per-lane equalization controls, ESM capability bitmaps, 16 GT/s and 32 GT/s link equalization/modified-TS/precoding/no-equalization-needed state.

Many fields represent status or capability bits rather than writeable controls. Some status fields are likely sticky or write-one-to-clear in hardware, and some control/mask/severity fields affect interrupt or error-propagation behavior. This chunk does not encode access mode, reset value, legal enumerations, reserved-bit preservation rules, or required programming order; those details must come from hardware documentation, generated address headers, and the AMDGPU call sites.

## Dependencies

The direct language dependency is only the C preprocessor. The constants become useful when paired with:

- The matching NBIO 7.7.0 register address header that defines offsets or indexed addresses for `BIFPLR2_2_*`, `BIFPLR3_2_*`, and `BIFPLR4_2_*` registers.
- AMDGPU NBIO/SOC15 register access helpers that read and write PCIe configuration or NBIO register spaces.
- Generic or AMD-local bitfield helper patterns that combine a field mask and shift, such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, or equivalent macros.
- PCI/PCIe architectural semantics for standard configuration space, PCIe capabilities, MSI, PME, AER, ACS, VC, multicast, L1 substates, DPC, RP PIO, ESM, and 16/32 GT/s link training behavior.

This chunk also depends structurally on neighboring chunks because the source file is one very large generated header. The BIFPLR blocks are repeated and prefix-sensitive; correctness depends on matching the right register-address macro with the same `BIFPLR*_2` mask/shift prefix.

## Risks

- The chunk starts mid-register. `BIFPLR2_2_PCIE_ESM_CAP_5` comments, shifts, and earlier masks are above line 125644, so this slice only shows the final `ESM_21P*` masks.
- The chunk ends mid-register. `BIFPLR4_2_DEVICE_CNTL` masks continue after line 128040, so this slice does not include masks for `USR_REPORT_EN`, `RELAXED_ORD_EN`, `MAX_PAYLOAD_SIZE`, `EXTENDED_TAG_EN`, `PHANTOM_FUNC_EN`, `AUX_POWER_PM_EN`, `NO_SNOOP_EN`, `MAX_READ_REQUEST_SIZE`, or `BRIDGE_CFG_RETRY_EN`.
- The `BIFPLR2_2`, `BIFPLR3_2`, and `BIFPLR4_2` blocks are highly repetitive. C macros provide no type safety, so a caller can accidentally combine a `BIFPLR3_2` field mask with a `BIFPLR4_2` register address or use a field from a similar but non-identical register.
- Error status, mask, severity, system-error, and exception registers use adjacent names. AER/DPC/RP PIO code must distinguish status-clearing values from masking or severity-programming values.
- Bridge aperture and PCI command fields are routing- and security-sensitive. Incorrect bus-number, I/O window, memory window, bus-master, memory-space, or I/O-space programming can break enumeration or expose unintended address ranges.
- Link equalization, ESM, 16 GT/s, and 32 GT/s fields are timing-sensitive hardware controls/status indicators. Using masks outside the expected hardware sequence can cause link training failures or misleading diagnostics.
- Capability-list and enhanced-capability fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR` are layout metadata. Treating them as ordinary writeable controls would be incorrect unless hardware documentation explicitly allows writes.
- Reserved-bit requirements are not expressed by these macros. Read/modify/write call sites must preserve reserved bits and avoid assuming a full-width mask is safe to write merely because it is defined here.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `BIFPLR2_2_PCIE_ESM_CAP_5`, including its register comment and shift macros, is above line 125644.
- Previous chunks likely contain the earlier `BIFPLR2_2` PCI/PCIe capability fields needed to understand the full generated block before the ESM and high-speed link tail shown here.
- Next chunk: the rest of `BIFPLR4_2_DEVICE_CNTL` and later `BIFPLR4_2` device/link/slot/root/capability groups continue after line 128040.
- Register address definitions are outside this mask header slice; without them, this report cannot map these masks to offsets or identify the exact access path for each hardware register.
- Runtime users and required sequencing are outside this chunk. AER clearing, DPC handling, RP PIO reporting, MSI/PME setup, bridge aperture programming, ACS/multicast enablement, L1 PM substate setup, and link equalization/ESM handling must be resolved in AMDGPU NBIO/PCIe code and hardware documentation.
