# Chunk Research: chunk_df8ce08d9598_0046

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 109889-112367

## Scope

This chunk is a generated-style AMD NBIO 7.0 register shift/mask header slice. It contains only C preprocessor constants for hardware register bit fields. There are no functions, structs, enums, typedefs, variables, includes, executable statements, direct MMIO accesses, or runtime decisions in this range.

The visible API consists of macros using the standard generated naming forms:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk spans 2,479 source lines and contains 2,131 `#define` lines plus 342 register/address-block comments. It starts mid-register at the final visible mask for `BIF_CFG_DEV0_EPF4_2_PCIE_PWR_BUDGET_DATA__POWER_RAIL_MASK`, finishes the tail of endpoint function `EPF4`, covers complete generated field-mask blocks for `EPF5` and `EPF6`, and then covers the beginning of `EPF7` through the `//BIF_CFG_DEV0_EPF7_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` marker only.

## APIs And Data Defined

The public compile-time API is a flat macro namespace for PCI/PCIe configuration-space field extraction and insertion on `BIF_CFG_DEV0_EPF<n>_2_*` registers. The macro prefix identifies device 0, endpoint function number, and NBIO BIF CFG decode path; the suffix identifies the field shift or raw bit mask.

Visible macro families:

- `BIF_CFG_DEV0_EPF4_2_*` tail: completes the power-budget data field with `POWER_RAIL_MASK`, then defines the power-budget capability, Dynamic Power Allocation extended capability, DPA capability/status/control/substate power-allocation fields, ACS extended capability/cap/control fields, and ARI extended capability/cap/control fields for `EPF4`.
- `BIF_CFG_DEV0_EPF5_2_*`: a complete address block beginning at `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`. It defines conventional PCI config header fields, PCI capability-list nodes, PCIe capability fields, MSI/MSI-X fields, SATA capability fields, vendor-specific extended capability fields, Advanced Error Reporting fields, BAR extended capability fields, power-budget fields, DPA fields, ACS fields, and ARI fields.
- `BIF_CFG_DEV0_EPF6_2_*`: another complete address block with the same generated layout as `EPF5`, under `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`.
- `BIF_CFG_DEV0_EPF7_2_*` beginning: starts at `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp` and defines the conventional PCI header, PM capability, USB/SATA-related capability markers, PCIe capability, MSI/MSI-X, SATA, and vendor-specific extended capability fields. The chunk ends at the AER extended capability marker before any AER field macros for `EPF7` are visible.

Major register groups and fields exposed for the complete `EPF5`/`EPF6` blocks include:

- PCI identity and command/status: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class-code bytes, cache-line size, latency timer, header type, BIST, six BARs, adapter/subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, and grant/latency bytes.
- Capability list records: vendor capability, PM capability, PCIe capability, MSI, MSI-X, SATA capability, vendor-specific extended capability, AER, BAR extended capability, power budget, DPA, ACS, and ARI capability headers with `CAP_ID`, `NEXT_PTR`, and where applicable `CAP_VER`.
- Power management: PM capability and status/control fields such as `POWER_STATE`, `PME_EN`, `DATA_SELECT`, `DATA_SCALE`, `PME_STATUS`, `B2_B3_SUPPORT`, `BUS_PWR_EN`, and `PMI_DATA`.
- PCIe device and link capability/control/status: payload size, read request size, relaxed ordering, extended tags, FLR, link speed/width, ASPM/RCB/common-clock/extended-sync controls, bandwidth management, equalization, Gen2/Gen3 capability/control/status, LTR, OBFF, atomic operation, ARI forwarding, IDO, and TLP prefix controls.
- Interrupt capabilities: MSI enable/multiple-message/64-bit/per-vector masking fields, MSI address/data/mask/pending fields, MSI-X table/PBA BIR and offset fields, MSI-X table size, function mask, and enable.
- Error reporting: AER uncorrectable status/mask/severity fields, correctable status/mask fields, first-error pointer, ECRC generation/check capability and enable bits, multiple header recording capability, TLP prefix log presence, header logs, and TLP prefix logs.
- Resource sizing and power extension fields: BAR1-BAR6 size supported/control fields, power-budget data selection/data/capability fields, DPA substate latency/allocation/status/control fields, ACS capability/control bits, and ARI capability/control bits.
- SATA and vendor-specific capability fields: SATA capability revision, BAR location/offset, IDP index/data, vendor-specific header length/revision/ID, and scratch registers.

## Control Flow

There is no runtime control flow in this chunk. It has no branches, loops, calls, returns, locking, polling, interrupt handling, or error paths.

The implied consuming flow is external:

1. AMDGPU/NBIO code includes this generated shift/mask header together with matching offset/default headers.
2. A caller selects the endpoint-function register address from a companion generated header or register table.
3. For reads, the caller masks the raw register value with a `_MASK` macro and shifts by the matching `__SHIFT` macro.
4. For writes, the caller shifts a field value by `__SHIFT`, constrains it with `_MASK`, and merges it into a register image before using an MMIO, config-space, or indirect BIF access helper defined elsewhere.

This file therefore controls bit placement for hardware register access but does not itself perform access or sequencing.

## State And Data Effects

The chunk defines no mutable software state and has no direct side effects. The represented state is hardware-visible PCI/PCIe configuration and extended-capability state for AMD NBIO 7.0 BIF endpoint functions.

State represented by the visible fields includes:

- PCI configuration identity, class, command, status, BAR, ROM BAR, subsystem, interrupt, and capability-pointer state.
- PCIe device/link negotiated capability and control state: payload, read request, link speed/width, ASPM, common clock, retraining, slot clock, equalization, LTR, OBFF, atomic operations, ARI, IDO, and TLP prefix behavior.
- Power-management state: PM capability/status/control, power-budget table selection/data, DPA capability, substate allocation, DPA status, and DPA control.
- Interrupt-delivery state: MSI/MSI-X capability control, MSI message address/data, mask/pending arrays, MSI-X table/PBA location, MSI-X function mask, and MSI-X enable.
- Error-reporting state: PCI legacy status bits plus AER uncorrectable/correctable status, masks, severity, ECRC controls, first-error pointer, header logs, and TLP prefix logs.
- Access-control and routing state: ACS capability/control bits and ARI function-group/next-function fields.
- Vendor/SATA auxiliary state: SATA capability, IDP index/data, vendor-specific extended capability metadata, and scratch registers.

Incorrect definitions here do not alter software state directly, but consumers trust these constants when accessing hardware. A bad shift or mask can silently read the wrong status bit, clear the wrong sticky error, program the wrong link/control field, or expose the wrong resource aperture while still compiling.

## Dependencies

- The surrounding header context, include guard, license, and earlier/later generated definitions are outside this line range.
- The constants are meaningful only with companion NBIO 7.0 generated register-address/default headers, such as `nbio_7_0_offset.h`, `nbio_7_0_default.h`, or related NBIO/BIF register headers in the same generated include tree.
- Runtime users depend on AMDGPU register access helpers and PCIe configuration handling code outside this file. This chunk provides bit positions and masks, not register offsets, access methods, locks, delays, polling rules, or error-clearing sequences.
- The macro naming convention is itself a dependency. Callers and generated helpers may use token pasting or exact names, so the full `BIF_CFG_DEV0_EPF<n>_2_<REGISTER>__<FIELD>` spelling is part of the API.
- Access semantics are external. The masks do not say whether a field is read-only, read/write, write-one-to-clear, sticky status, self-clearing command, reset-dependent, privileged, reserved, or unsafe on a given ASIC stepping.
- The repeated `EPF5` and `EPF6` layouts imply a generated per-function template, but validating identity with `EPF0`-`EPF4` and the remainder of `EPF7` requires adjacent chunks.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Every `__SHIFT` must match the low bit of the corresponding `_MASK`, and every mask width must match the hardware field width.
- Several field names contain words like `MASK`, `STATUS`, `CNTL`, `EN`, and `CLEAR`; consumers must distinguish field purpose from macro suffix. For example, an AER mask-register field named `DLP_ERR_MASK` still has both a shift macro and a raw mask macro.
- AER and PCI status fields are high risk because status, mask, severity, enable, clear, and logging fields are adjacent and visually similar. Read/modify/write code can accidentally clear or hide diagnostic state if it writes back stale status bits.
- MSI/MSI-X fields are interrupt-routing sensitive. Misprogramming message address/data, table/PBA offsets, function mask, or enable bits can break interrupts or route them incorrectly.
- BAR and ROM BAR masks cover address/resource configuration. Using the wrong endpoint-function prefix or BAR control field can size or expose the wrong aperture.
- PCIe link and device control fields can affect link training, ordering, payload sizing, completion timeout, atomic operations, LTR/OBFF, and FLR. Bad masks may surface as intermittent training failures, performance regressions, or reset hangs.
- ACS and ARI fields affect routing, isolation, and function enumeration. Incorrect values are especially risky in multi-function or virtualized configurations.
- Reserved fields are exposed in several registers, especially slot capability/status/control placeholders. Callers should avoid writing arbitrary reserved bits unless generated firmware sequences or hardware documentation explicitly require it.
- The line range is not aligned to complete register groups at either boundary, so local completeness checks must account for a partial first register and a terminal register marker with no following macros.

## Unresolved Cross-Chunk References

- Lines before 109889 contain the register marker and earlier shift/mask definitions for `BIF_CFG_DEV0_EPF4_2_PCIE_PWR_BUDGET_DATA`, including `BASE_POWER`, `DATA_SCALE`, `PM_SUB_STATE`, `PM_STATE`, `TYPE`, and the `POWER_RAIL__SHIFT` definition. This chunk only sees the final `POWER_RAIL_MASK`.
- Earlier chunks contain the rest of `BIF_CFG_DEV0_EPF4_2_*` and likely the complete `EPF0`-`EPF4` generated blocks. They are needed to compare the full endpoint-function template and identify any function-specific exceptions.
- Lines after 112367 contain the actual `BIF_CFG_DEV0_EPF7_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` shift/mask macros and the remainder of the `EPF7` AER, BAR, power-budget, DPA, ACS, and ARI definitions.
- Companion address/default headers are required to map these field masks to offsets and reset values. This chunk alone cannot identify MMIO/config offsets or default hardware values.
- Runtime call sites are outside this chunk. Hardware access ordering for FLR, link retraining, MSI/MSI-X enable, AER clearing, DPA programming, ACS/ARI changes, and BAR sizing must be resolved in AMDGPU NBIO/BIF code and hardware documentation.
