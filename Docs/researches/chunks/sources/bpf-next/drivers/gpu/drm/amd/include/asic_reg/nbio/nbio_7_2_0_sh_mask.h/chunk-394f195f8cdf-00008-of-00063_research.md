## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a hardware register shift/mask header for AMD NBIO 7.2.0 PCIe/BIF register fields. It contains only preprocessor constants, mapping register field names to bit shifts and bit masks. The visible region starts inside `BIFPLR0` PCIe equalization/CCIX definitions, then enters `addressBlock: nbio_pcie0_bifplr1_cfgdecp` and defines many `BIFPLR1_*` PCI/PCIe configuration-space fields.

Important symbol patterns:
- Every field is represented as:
  - `REGISTER__FIELD__SHIFT`
  - `REGISTER__FIELD_MASK`
- Masks use `L`-suffixed integer constants, mostly 8/16/32-bit register masks.
- Repeated lane definitions exist for lanes `0..15`, especially equalization and margining controls.
- `BIFPLR1_COMMAND`, `STATUS`, class-code, bridge bus/window, interrupt, MSI, PM, PCIe capability, link, slot, root, ACS, VC, AER, DPC, DLF, PHY 16GT, ESM, margining, and CCIX capability fields are visible.

Major visible register groups:
- `BIFPLR0_ESM_LANE_*_EQUALIZATION_CNTL_20GT/25GT`: downstream/upstream transmit preset fields for high-speed PCIe ESM lane equalization.
- `BIFPLR1_*` conventional PCI config registers: vendor/device ID, command/status, revision/class, cache/latency/header/BIST, bridge bus numbering, IO/memory/prefetchable windows, ROM base, interrupt line/pin, bridge controls.
- Power management and PCIe capability blocks: `PMI_*`, `PCIE_CAP`, `DEVICE_CAP/CNTL/STATUS`, `LINK_CAP/CNTL/STATUS`, `SLOT_*`, `ROOT_*`, `DEVICE_CAP2/CNTL2`, `LINK_CAP2/CNTL2/STATUS2`.
- PCIe extended capabilities: vendor-specific, VC, serial number, AER, secondary PCIe, ACS, multicast, L1 PM substate, DPC, DLF, 16GT PHY, margining, CCIX.
- Error-reporting fields include AER uncorrectable/correctable status, mask, severity, header logs, root error status/source ID, and DPC RP PIO error/status/mask/severity/sys-error/exception/log fields.

Dependencies are purely compile-time: downstream C code includes this header to construct or decode MMIO/config-space register values using these constants. The chunk itself declares no functions, types, storage, or include dependencies. It depends on naming consistency with companion address/register offset headers, which are not visible here.

Integration role: this header is ABI/binary-tooling-relevant because these bit positions define the contract between the AMDGPU driver and NBIO/PCIe hardware registers. Callers likely combine masks and shifts with read/modify/write helpers elsewhere. The constants also support diagnostics and register dumps where raw register values are decoded into named fields.

Risks:
- A wrong shift or mask silently programs or decodes the wrong hardware bit.
- Repeated lane blocks are highly mechanical; copy/paste generation errors can be hard to spot.
- Several fields use identical names ending in `_MASK_MASK` where the field itself is named `*_MASK`; this is intentional by naming convention but easy to misuse.
- The chunk begins and ends mid-file, so include guards, generation metadata, register offsets, and adjacent related definitions are not visible.
- Some registers are reserved placeholders with full-width masks; treating those as writable semantic fields would be unsafe without the missing hardware context.

Study notes:
- Read these constants as a register-map schema, not executable logic.
- For a field value, expected usage is generally: clear `FIELD_MASK`, then insert `(value << FIELD__SHIFT) & FIELD_MASK`.
- Compare `BIFPLR1_PCIE_LANE_*_EQUALIZATION_CNTL`, `BIFPLR1_LANE_*_EQUALIZATION_CNTL_16GT`, and `BIFPLR1_LANE_*_MARGINING_*` blocks to understand how per-lane PCIe tuning is represented.
- Error paths should pay special attention to AER and DPC masks/status/severity fields, since those govern reporting and containment behavior.
