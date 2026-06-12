# Chunk Research: chunk_ea1be69960e2_0061

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 146031-148504

## Scope

This chunk is a generated NBIO 7.2.0 PCIe configuration shift/mask slice. It contains C preprocessor `#define` constants and register/address-block comments only; there are no functions, structs, enums, conditionals, or executable statements.

The range starts inside `BIF_CFG_DEV1_EPF0_1_PCIE_TPH_ST_TABLE_51`, with only the lower/upper entry masks visible for table 51, then covers the tail of DEV1 EPF0's TPH, DLF, 16GT PHY, lane equalization, and lane margining definitions. It then switches at line 146528 to `addressBlock: nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, covering a broad DEV1 EPF1 PCI/PCIe configuration-space macro block. At line 147844 it switches to `addressBlock: nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, covering the beginning and middle of DEV2 EPF0 configuration-space definitions. The chunk ends inside `BIF_CFG_DEV2_EPF0_1_PCIE_UNCORR_ERR_STATUS`, after the `RCV_OVFL_STATUS_MASK` line and before the rest of that register's masks.

Within the requested range there are 2,125 visible `#define` lines: 1,066 `__SHIFT` macros and 1,059 `_MASK` macros. The local API convention is:

- `REGISTER__FIELD__SHIFT` gives the field's starting bit.
- `REGISTER__FIELD_MASK` gives the packed field mask, usually with an `L` suffix.
- Register comments such as `//BIF_CFG_DEV1_EPF1_1_COMMAND` group the following field macros.
- `addressBlock` comments identify generated PCIe config decoder blocks for device/function instances.

## APIs And Data Defined

The public surface is a large set of preprocessor symbols for extracting and composing NBIO PCIe configuration-space bitfields. These symbols are intended to be used with matching generated offset definitions, register access helpers, and AMDGPU token-pasting macros.

Major visible register families include:

- DEV1 EPF0 tail: TPH steering table entries 51-63, Data Link Feature enhanced capability/list/status fields, 16GT PHY enhanced capability list, 16GT link status/equalization/parity fields, lane 0-15 16GT equalization presets, PCIe margining capability/status, and lane 0-15 margining control/status fields.
- DEV1 EPF1 conventional PCI header/config fields: vendor/device IDs, command/status, revision/class/interface, cache/latency/header/BIST, BAR1-BAR6, CardBus CIS pointer, subsystem adapter IDs, ROM base, capability pointer, interrupt line/pin, min grant, max latency, and vendor capability list.
- DEV1 EPF1 power and PCIe capability fields: PMI capability/list/status/control, serial bus release number, frame-length adjust, DBESL/DBESLD, PCIe capability/list, device capability/control/status, link capability/control/status, device/link capability 2, control 2, and status 2.
- DEV1 EPF1 interrupt capabilities: MSI capability/list/message control, MSI address/data/ext-data/mask/pending variants including 64-bit forms, plus MSI-X capability/list/message control/table/PBA.
- DEV1 EPF1 extended capabilities: vendor-specific capability/header/scratch registers, Advanced Error Reporting status/mask/severity/correctable-error/capability/log fields, BAR enhanced capability and BAR1-BAR6 sizing/control fields, power-budgeting capability/data, Dynamic Power Allocation capability/status/control/substate allocation, ACS, PASID, ARI, TPH requester capability/control, and TPH steering tables 0-63.
- DEV2 EPF0 conventional PCI header/config fields: the same vendor/device/command/status/class/header/BAR/capability/interrupt/basic power-management pattern as DEV1 EPF1.
- DEV2 EPF0 PCIe capability and interrupt fields: PCIe capability/list, device/link capability/control/status including generation-2 fields, MSI/MSI-X definitions, vendor-specific enhanced capability/header/scratch registers.
- DEV2 EPF0 Virtual Channel and AER start: VC enhanced capability, port VC capability/control/status, VC0/VC1 resource capability/control/status, AER enhanced capability list, and the beginning of uncorrectable error status.

Field examples show standard PCI/PCIe semantics encoded as bit layouts: command enables (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `INT_DIS`), status bits (`CAP_LIST`, abort/parity/system-error flags), link training/speed/width fields, completion timeout/ARI/atomic/LTR/OBFF controls, AER error bits, MSI/MSI-X enable/mask/table fields, ACS/PASID/ARI isolation and addressing controls, and TPH steering table lower/upper entries.

## Control Flow

There is no direct runtime control flow in this chunk. It affects runtime behavior only through code that includes this generated header and uses the macros to build read/modify/write values for hardware registers.

Typical consuming flow is:

1. NBIO 7.2 code includes `nbio_7_2_0_offset.h` and `nbio_7_2_0_sh_mask.h`.
2. Register helpers paste register and field names into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` symbols.
3. Driver code reads a PCIe/NBIO register, clears or preserves masked bits, inserts shifted field values, and writes the result through MMIO or indexed register helpers.
4. The hardware-visible state changes in NBIO PCIe endpoint/function configuration spaces, including link, interrupt, error-reporting, power, TPH, margining, ACS/PASID/ARI, VC, and BAR-size controls.

Because these are preprocessor constants, bad masks or wrong instance names generally compile successfully and fail as incorrect hardware programming.

## State And Data Effects

The chunk itself has no mutable C state and performs no reads or writes. It describes mutable hardware state addressed elsewhere.

Hardware state represented in this slice includes:

- DEV1 EPF0 PCIe 16GT and margining state: link equalization completion/phase/request bits, local/retimer parity mismatch status, per-lane downstream/upstream 16GT TX presets, margining readiness, software readiness, receiver number, margin type, usage model, payload, and matching per-lane status mirrors.
- DEV1 EPF1 PCI configuration state: command enables, status/error flags, BAR and ROM base fields, capability pointers, class/header metadata, subsystem IDs, interrupt routing bytes, and PCI power-management state.
- DEV1 EPF1 PCIe link/device state: max payload, phantom functions, extended tags, L0s/L1/ASPM controls, relaxed ordering, no-snoop, AUX power, DRS, link speed/width/training, device/link generation-2 capabilities, completion timeout, ARI, atomic operations, ID-based ordering, LTR, OBFF, ten-bit tags, and end-to-end TLP prefix controls.
- DEV1 EPF1 interrupt state: MSI enable, multiple-message capability/enable, 64-bit and per-vector masking support, MSI address/data/mask/pending registers, MSI-X table size/function mask/enable, table BIR/offset, and PBA BIR/offset.
- DEV1 EPF1 reliability and isolation state: AER uncorrectable/correctable status, masks and severity, ECRC controls, header/TLP prefix logs, ACS control, PASID capability/control, ARI capability/control, and TPH requester mode/table state.
- DEV1 EPF1 power/state extensions: power budgeting selection/data/system allocation and DPA substates, latency indicators, enabled substate status, and per-substate power allocation bytes.
- DEV2 EPF0 state for the same PCI/PCIe, MSI/MSI-X, vendor-specific, VC, and early AER surfaces visible before the chunk boundary.

Names containing `STATUS`, `CAP`, `SUPPORTED`, `PENDING`, `LOG`, `SIZE`, or `CURRENT` are likely status/capability/readback fields by convention. Names containing `CNTL`, `EN`, `MASK`, `SEVERITY`, `SELECT`, `LOAD`, `MAP`, or `BASE_ADDR` are likely configuration/control fields. This header does not encode access permissions, reset values, side effects, or write-one-to-clear rules.

## Dependencies

- Direct users of this header include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`, which includes both `nbio/nbio_7_2_0_offset.h` and `nbio/nbio_7_2_0_sh_mask.h`.
- Display resource files `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` include the matching NBIO 7.2.0 offset header for register-address definitions.
- The constants depend on matching generated offset symbols in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`; this chunk supplies field layout only, not register addresses or base indexes.
- Register access depends on AMDGPU NBIO/MMIO helper code outside this generated header.
- The source of truth is likely AMD's generated ASIC register database. This file is a generated C projection, so exact token spelling and numeric values are part of the contract.
- Neighboring chunks provide the missing start of DEV1 EPF0 TPH table 51, earlier DEV1 EPF0 config-space fields, and the continuation of DEV2 EPF0 AER plus later DEV2 EPF0 capability blocks.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently set the wrong PCIe configuration bit.
- Instance prefixes matter. `BIF_CFG_DEV1_EPF0_1`, `BIF_CFG_DEV1_EPF1_1`, and `BIF_CFG_DEV2_EPF0_1` describe different generated device/function blocks; their repeated field layouts should not be interchanged unless the caller intentionally targets that instance.
- The chunk starts and ends mid-register. Completeness checks for shift/mask pairs will produce false positives unless adjacent chunks are considered.
- Many fields are repeated across lanes 0-15, TPH tables 0-63, BAR1-BAR6, and DEV1/DEV2 blocks. Copy/paste mistakes can compile cleanly while addressing the wrong lane, table entry, BAR, function, or device.
- AER status, mask, and severity registers use very similar field names with different suffixes. Confusing status with mask or severity can hide errors, report the wrong severity, or fail to clear/report a PCIe fault as intended.
- MSI and MSI-X controls include enable, mask, pending, table, PBA, 32-bit, and 64-bit variants. A consumer must preserve unrelated fields and use the correct variant for the negotiated interrupt mode.
- Capability-list and enhanced-capability `NEXT_PTR` fields describe linked PCIe capability traversal. Incorrect values could expose a malformed capability chain to software reading config space.
- VC control/status fields include load/status handshakes. Setting `LOAD_*` bits without respecting hardware completion status could race VC arbitration/resource programming.
- Generated spelling is part of the API. Names such as `TPH_REQR_EXTND_TPH_REQR_SUPPORED`, `SURPDN_ERR_*`, and repeated `*_MASK_MASK` forms should not be normalized casually.

## Unresolved Cross-Chunk References

- Lines before 146031 contain the comment and shifts for `BIF_CFG_DEV1_EPF0_1_PCIE_TPH_ST_TABLE_51`; this chunk only includes that register's lower/upper entry masks.
- Earlier chunks define DEV1 EPF0's conventional PCI/PCIe headers and TPH table entries before 51, so the full DEV1 EPF0 capability block cannot be reconstructed from this chunk alone.
- Lines after 148504 complete `BIF_CFG_DEV2_EPF0_1_PCIE_UNCORR_ERR_STATUS` with the remaining masks for malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, atomic egress blocked, TLP prefix blocked, and poisoned TLP egress blocked status. They also continue into DEV2 EPF0 AER mask/severity/correctable-error and later capabilities.
- Absolute register offsets, base indexes, reset defaults, access permissions, and write-clear semantics are not present in this sh/mask slice and require the matching offset header, generated default/access data if available, driver code, or hardware documentation.
- This chunk exposes only some endpoint/function instances. Other chunks are needed to determine whether the repeated DEV1 EPF1 and DEV2 EPF0 layouts are identical by hardware design, generated template reuse, or partial instance specialization.
