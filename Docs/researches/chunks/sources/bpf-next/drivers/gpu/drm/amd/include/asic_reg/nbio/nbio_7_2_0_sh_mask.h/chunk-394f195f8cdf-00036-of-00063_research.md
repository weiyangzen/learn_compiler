## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO register bitfield header. It defines `#define` constants for register field shifts and masks, mainly for PCIe root-port configuration/decode blocks. There is no executable logic here; its role is to provide stable symbolic names for low-level MMIO/config-space bit manipulation elsewhere in the driver.

Important symbol groups visible:

- `BIFPLR5_0_PCIE_RP_PIO_*`: PIO error handling fields for unsupported request, completion abort, and completion timeout across config, I/O, and memory transactions. Variants include `MASK`, `SEVERITY`, `SYSERROR`, `EXCEPTION`, plus TLP header/prefix log registers.
- `BIFPLR5_0_PCIE_ESM_*`: Elasticity/extended speed mode capability and control fields, including supported ESM data-rate masks from `8P0G` through `28P0G`.
- `BIFPLR5_0_*16GT`, `*_20GT`, `*_25GT`: PCIe equalization and lane preset control fields for 16GT, 20GT, and 25GT operation. Lane-specific macros are repeated for lanes 0-15.
- `BIFPLR5_0_PCIE_MARGINING_*`: PCIe lane margining capability/status/control fields, repeated for lanes 0-15.
- `BIFPLR5_0_PCIE_CCIX_*`: CCIX capability, ESM requirement/control/status, transport capability, and optimized TLP format control fields.
- `BIFPLR6_0_*`: Start of a new `addressBlock: nbio_pcie0_bifplr6_cfgdecp`, defining standard PCI/PCIe config-space fields: vendor/device ID, command/status, bridge bus numbering, BAR-related windows, PM, MSI, PCIe capability, AER, VC, ACS, multicast, lane equalization, and related enhanced capability headers.

Dependencies are purely preprocessor-level. Consumers are expected to include this header alongside corresponding address/register offset definitions and use the masks/shifts with register read/write helpers. The naming convention encodes block, register, field, and whether the constant is a `__SHIFT` or `_MASK`.

Integration role: this header is ABI/binary-tooling relevant because these constants describe hardware register layouts. Driver code using them must preserve exact bit positions and widths when programming PCIe link speed, equalization, AER reporting, MSI, bridge windows, ACS, VC, CCIX/ESM, and lane margining behavior.

Risks and cautions:

- The chunk begins mid-definition: `PCIE_RP_PIO_MASK__MEM_CA_CPL__SHIFT` lacks the visible `#define` prefix and full symbol name context, so that first line should be treated as incomplete chunk-boundary data.
- Many masks use `L` suffix and include full-width values like `0xFFFFFFFFL`; consumers should use appropriately sized unsigned types to avoid signedness or width surprises.
- Repeated lane macros are mechanically patterned. Copy/paste or generation errors would be hard to spot manually, so validation should compare against the hardware register spec or generator source.
- Some field names repeat words such as `MASK_MASK` in error-mask registers; this appears to reflect register field naming, not necessarily a typo.
- Reserved fields are exposed as full masks in some registers. Code should avoid writing reserved bits unless the hardware programming guide explicitly requires it.

Study notes: read these macros as a map from PCIe capability/register documentation to C constants. For each register, `FIELD__SHIFT` gives the bit offset and `FIELD_MASK` gives the pre-shifted mask. Typical extraction is `(value & FIELD_MASK) >> FIELD__SHIFT`; typical update is clear mask, then OR shifted field value masked back into place.
