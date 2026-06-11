## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is a generated-style AMD GPU MMHUB register bitfield header. It defines C preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. No functions, structs, includes, or executable logic are visible.

Important visible symbol groups:

- `MMEA1_*`: tail of an MMEA1 block covering performance counter control/result selection, EDC counters and modes, DSM/error-injection controls, clock-gating/stall overrides, error status, miscellaneous arbitration/address-decode controls.
- `MMEA2_*`: begins at `// addressBlock: mmhub_ea_mmeadec2` and dominates the chunk. It covers DRAM/GMI/IO client-to-group maps, group-to-VC maps, lazy request accumulation, CAM depth/reorder controls, page-burst limits, priority aging/queuing/fixed/urgency coefficients, urgency masking, address normalization, address holes, non-power-of-two channel configuration, bank/misc decode configuration, address hash controls, harvest forcing, and repeated `ADDRDEC0/1/2` chip-select decode fields.
- Repeated 32-client mappings use two registers per path, with 2-bit group fields for `CID0..CID31`.
- Address-normalization fields use `BASE_ADDR`/`LIMIT_ADDR` masks such as `0xFFFFF000L`, implying register fields store page-aligned or shifted address ranges.
- Several mask-only domains occupy full high bits, e.g. `0x80000000L`, `0xFFFFFFFEL`, and `0xFFF00000L`.

Dependencies are purely textual: consumers must combine these masks/shifts with register address definitions and MMIO read/write helpers defined elsewhere. This file itself has no local dependency management and provides no type safety.

Integration role: this is hardware ABI surface for AMD DRM register programming. Driver code can use these constants to pack/unpack MMHUB fields without hardcoding bit positions. The naming ties fields to ASIC-specific MMHUB 9.4.1 register layout, so correctness depends on exact alignment with hardware documentation or generated register database.

Risks:

- The chunk starts and ends mid-file, so surrounding include guards, earlier register fields, and trailing `MMEA2_IO_WR_CLI2GRP_MAP0` definitions are not visible.
- A wrong mask/shift silently corrupts hardware register programming; there is no compile-time validation here that masks match shifts or field widths.
- Repeated blocks are easy to edit incorrectly by hand because DRAM/GMI/IO and `ADDRDEC0/1/2` sections are nearly identical.
- Hex constants with high bits set rely on C integer constant typing; consumers should avoid assumptions about signedness and use appropriate unsigned register types.

Study notes: read this as a register map, not normal application code. Track each register by prefix, then field names by hardware function: mapping, arbitration/priority, address normalization, address decode, ECC/EDC, and injection/status. When debugging callers, verify both the register address source and the matching `_SHIFT`/`_MASK` pair from this header.
