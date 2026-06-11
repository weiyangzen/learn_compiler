## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`

This chunk is the start of a Realtek `rtw89` RTL8852A PHY table source file. It contains data, not executable logic: large `static const struct rtw89_reg2_def` arrays of register/value pairs used to program hardware configuration tables.

Important visible symbols:

- `rtw89_8852a_phy_bb_regs[]`: baseband PHY register table. It programs many 32-bit register offsets and values, including repeated writes and paired path-style regions such as `0x58xx`/`0x78xx` and `0x12xx`/`0x32xx`.
- `rtw89_8852a_phy_radioa_regs[]`: radio-A RF register table. It starts with many conditional-looking selector records, then RF register writes in small address space offsets like `0x000`, `0x018`, `0x033`, `0x03e`, `0x03f`, `0x0ed`, `0x0ef`.
- Included headers: `phy.h`, `reg.h`, and `rtw8852a_table.h`, which provide the table struct/type definitions and the surrounding rtw89 PHY/register integration.

The tables use ordinary register-looking offsets mixed with high-bit command/sentinel-looking entries such as `0xF0...`, `0x80...`, `0x90...`, `0x40000000`, `0xA0000000`, and `0xB0000000`. The exact interpreter semantics are not visible in this chunk, but the repeated pattern strongly indicates the same `rtw89_reg2_def` stream encodes both direct writes and conditional/band/channel/path selection metadata. Do not treat every first field as a raw MMIO/RF register address without consulting the table loader.

Integration-wise, this file is firmware-adjacent driver data for hardware initialization/calibration. The visible arrays are `static const`, so this chunk alone does not expose public C symbols; later, unavailable parts of the file may wrap these arrays in exported table descriptors. Binary/tooling impact is mostly `.rodata` size and exact table ordering rather than function ABI.

Risks and study notes:

- Ordering is critical: duplicate writes to the same register, such as repeated `0x704`, `0xC60`, `0x12EC`, `0x32EC`, `0x03F`, and others, are likely intentional sequencing.
- The data is almost entirely magic constants; symbolic validation is difficult without the corresponding hardware spec or table parser.
- Conditional selector records make mechanical edits risky, especially around repeated `0x80...`/`0x90...`/`0xA...`/`0xB...` blocks.
- This is a partial chunk ending mid-entry, so no conclusion can be drawn about final descriptors, array sizes, radio-B tables, TX power tables, or how these arrays are registered with the driver.
