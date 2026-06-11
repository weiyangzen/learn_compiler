## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a partial view of an AMD DRM ASIC register shift/mask header. It defines C preprocessor constants for bitfield positions and masks in NBIO 6.1-related registers, especially Synopsys `DWC_E12MP_PHY_X4_NS_X4_3` PHY lane/common-memory register blocks.

Important symbols are all `#define`s following the pattern:

- `REGISTER__FIELD__SHIFT`: bit offset for a register field.
- `REGISTER__FIELD_MASK`: bit mask for that field.
- `RESERVED_15_8_MASK` / `RESERVED_15_8__SHIFT`: reserved upper byte in many 16-bit PHY registers.
- `RAWCMN_DIG_MEM_*__DATA_MASK 0xFFFFL`: full 16-bit data field for raw common digital memory rows.

The visible named register groups include lane 3 analog RX controls such as `ANA_RX_DCC_OVRD`, `ANA_RX_PWR_CTRL1`, `ANA_RX_PWR_CTRL2`, `ANA_RX_MISC_OVRD`, `ANA_RX_CDR_AFE`, `ANA_RX_TERM`, `ANA_RX_SLC_CTRL`, `ANA_RX_ATB_*`, and calibration mux controls. These expose fields for RX clock/data recovery, analog test bus measurement, power enables, overrides, loopback, slicer control, termination, DFE/deserializer enablement, and calibration mux selection.

A large portion of the chunk is repetitive raw-memory mapping for `RAWCMN_DIG_MEM_CMN2`, `CMN3`, `CMN4`, and `CMN5`, arranged as banks `B0` through `B7` and rows `R0` through `R31` where visible. Each row exposes only a `DATA` field at shift `0x0` with mask `0xFFFFL`, suggesting full-register 16-bit payload access rather than named subfields.

Dependencies are purely preprocessor-level: this header supplies constants to C code that performs register read/modify/write operations. It has no visible functions, types, includes, or runtime logic in this chunk. Its integration role is ABI/binary-tooling-relevant because these constants encode hardware register layouts; callers depend on exact shifts and masks matching the ASIC register specification.

Risks are mainly correctness and maintainability risks. A wrong mask or shift would silently program the wrong hardware bits. Many fields are override or power-control bits, so misuse can affect PHY bring-up, link stability, loopback/debug behavior, or analog measurement state. The generated/repetitive memory definitions are also easy to misread: nearly identical identifiers differ only by common block, bank, and row. The chunk begins and ends mid-file, so include guards, register address definitions, and consumers are not visible here.

Study notes: read these constants alongside the matching register offset header and the driver code that uses them. Treat `*_SHIFT` and `*_MASK` as a pair. Pay close attention to lane-specific prefixes such as `LANE3` and common-memory prefixes such as `RAWCMN_DIG_MEM_CMN*`; they likely map to different hardware address spaces even when their field layouts are identical.
