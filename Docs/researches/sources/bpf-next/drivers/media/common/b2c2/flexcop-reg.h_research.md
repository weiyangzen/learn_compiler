# Research: sources/bpf-next/drivers/media/common/b2c2/flexcop-reg.h

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/b2c2/flexcop-reg.h`
- Purpose: central register/enum definition layer for FlexCop chips, including endianness-selected register-union layout and register-address constants.
- Important symbols: enums for `flexcop_revision_t`, `flexcop_device_type_t`, bus type, I2C ports, SRAM destinations/speeds/types, DMA indexes, and the `flexcop_ibi_register` register map; `flexcop_set_ibi_value()` macro performs read-modify-write of a named bitfield.
- Dependencies: includes either `flexcop_ibi_value_le.h` or `_be.h` based on compile-time endianness; exports `ibi_zero`.
- Integration role: every FlexCop source file depends on these symbolic register names and bitfield unions instead of open-coded masks.
- Risks: the macro assumes a local variable named `fc`; register enums must match silicon addresses exactly; endian split means any mismatch between generated LE/BE layouts would be catastrophic at runtime.
- Study notes: this file is the ABI contract between driver code and hardware register layout; reading it first clarifies later `v.reg.field` access patterns.
