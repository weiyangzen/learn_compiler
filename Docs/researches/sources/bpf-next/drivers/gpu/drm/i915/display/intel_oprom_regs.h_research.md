# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_oprom_regs.h

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_oprom_regs.h`
- Purpose: MMIO register definitions for option ROM / SPI static-region access.
- Important symbols: `PRIMARY_SPI_TRIGGER`, `PRIMARY_SPI_ADDRESS`, `PRIMARY_SPI_REGIONID`, `SPI_STATIC_REGIONS`, `OROM_OFFSET`, and masks `OPTIONROM_SPI_REGIONID_MASK`, `OROM_OFFSET_MASK`.
- Dependencies: `_MMIO` and `REG_GENMASK` register-definition macros.
- Integration role: low-level register ABI header for code that needs option ROM location/region metadata.
- Risks/study notes: header only; actual semantics depend on users elsewhere. New copyright year suggests recent addition or extraction.
