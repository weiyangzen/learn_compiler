# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`
Chunk count: 7

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c/chunk-d13a864f57ad-00001-of-00007_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c/chunk-d13a864f57ad-00002-of-00007_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c/chunk-d13a864f57ad-00003-of-00007_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c/chunk-d13a864f57ad-00004-of-00007_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c/chunk-d13a864f57ad-00005-of-00007_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c/chunk-d13a864f57ad-00006-of-00007_research.md` |
| 7 | 1572864-1745790 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c/chunk-d13a864f57ad-00007-of-00007_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d13a864f57ad-00001-of-00007`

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

### Chunk 2: `chunk-d13a864f57ad-00002-of-00007`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`

This chunk is a partial view of a large static hardware table: almost all visible source is C initializer data in `{ key, value }` pairs. No declaration name, type, includes, or consumer code are visible in this chunk, so the exact table identity cannot be confirmed here.

The visible data appears to encode Realtek `rtw8852a` register or RF/PHY programming sequences. Important recurring keys include `0x033`, used like an index selector with monotonically changing values; `0x03F`, carrying most payload values; `0x0EE`, which is written with `0x00000000` and `0x00004000` at a transition; and high-bit pseudo-address/control keys such as `0x80010000`, `0x90010001`, `0x90010002`, `0x9025...`, `0x9036...`, `0xA0000000`, `0xB0000000`, and `0x40000000`. The values form repeated blocks keyed by `0x033` indices, with mirrored sequences for suffixes `...01` and `...02`, suggesting paired hardware paths or contexts, but the chunk itself does not define those meanings.

The integration role is data-driven: this table is likely consumed elsewhere by rtw89 table-loading code that interprets ordinary register keys and special control keys differently. Correctness depends on the external interpreter understanding the high-bit markers, block boundaries, and selector/value ordering exactly. The table likely affects device bring-up, calibration, channel/rate behavior, or PHY/RF tuning rather than general kernel logic.

Risks are mostly data integrity risks. A single changed hex constant, deleted sentinel-like marker, reordered pair, or malformed entry could silently alter hardware behavior. The chunk begins and ends mid-initializer, so syntax, array type, table name, and final terminators cannot be verified from this view. The repetition is probably intentional; deduplicating or “simplifying” it would be unsafe without the generator or hardware spec.

Study notes: read this as firmware-like configuration, not algorithmic C. Track blocks by `0x033` index, then compare repeated sub-blocks under `0x80010000`, `0x900...01`, `0x900...02`, `0xA0000000`, and `0xB0000000`. The transition around `0x0EE` and the later larger payloads like `0x00003BEF`, `0x000039EE`, and `0x000019D8` likely marks a new table region or mode.

### Chunk 3: `chunk-d13a864f57ad-00003-of-00007`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`

This chunk is almost entirely table-driven RF/PHY programming data for the RTW8852A device. It ends one large anonymous-in-chunk `struct rtw89_reg2_def` array and begins `static const struct rtw89_reg2_def rtw89_8852a_phy_radiob_regs[]`, so this file segment is a firmware-like register script rather than executable control flow.

Important visible symbols and configuration:
- `rtw89_8852a_phy_radiob_regs[]` is a `static const struct rtw89_reg2_def` table.
- Entries are register/value pairs, but many values are clearly script/control opcodes rather than plain MMIO writes.
- Repeated selectors such as `0x80010000`, `0x90010001`, `0x90020001`, `0x90250001`, `0x90360002`, `0xA0000000`, `0xB0000000` partition writes per RF path / chain / bank.
- Repeated micro-sequences use `0x033`, `0x03E`, `0x03F`, `0x0ED`, `0x0EE`, `0x0EF`, suggesting indexed table writes with page/bank switching.
- Visible calibration/config blocks include dense value sweeps like `0x000039EF`, `0x000001FF`, `0x000000FB`, `0x00077A7C`, `0x00000427`, and per-path overrides around regs `0x051`-`0x054`, `0x060`-`0x066`, `0x0CC`, `0x0ED`.

Dependencies and integration role:
- Hard dependency on `struct rtw89_reg2_def` and on some interpreter/writer elsewhere in the driver that understands these pseudo-register opcodes.
- By naming and shape, `rtw89_8852a_phy_radiob_regs[]` appears to be the Radio-B initialization/programming table used during PHY/RF bring-up for the 8852A.
- The preceding table tail shows the same pattern, so this source file likely centralizes multiple static hardware tables consumed by init/calibration paths rather than runtime logic.

Risks:
- Extremely brittle data: a single hex change can silently alter RF behavior, gain tables, calibration flow, or path-specific tuning.
- The selector-heavy format is hard to diff and easy to mis-edit because semantic meaning is encoded positionally.
- Partial asymmetries matter: some paths deliberately use different values (`0x9026*`, `0x9033*`-`0x9036*` often diverge), so “cleanup” deduplication would be risky.
- Without the interpreter code, it is not safe to assume every first field is a literal hardware register.

Study notes:
- Read this as a command stream, not a normal register map.
- Track recurring phases: bank select (`0x0EF`/`0x0ED`), index select (`0x033`), indexed data (`0x03E`/`0x03F`), then per-path replication blocks.
- The transition into `rtw89_8852a_phy_radiob_regs[]` is a useful boundary: earlier content looks like one completed RF/PHY table; the new symbol starts a distinct Radio-B script.
- To understand meaning, the next file(s) to inspect would be the code that consumes `rtw89_reg2_def` tables and any enum/macros defining these high-bit selector values.

### Chunk 4: `chunk-d13a864f57ad-00004-of-00007`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`

This chunk is a partial view of a large Realtek `rtw89` hardware table: a C initializer made of `{address_or_opcode, value}` pairs. It contains no visible function definitions or symbol names in this slice; the code is data, likely compiled into the driver and later replayed by table-loading logic elsewhere.

Important visible entries are repeated register/control pairs such as `0x033`, `0x03E`, `0x03F`, `0x0EE`, and `0x0EF`. `0x033` appears to select an index/page/channel-like row before many writes. `0x03F` carries most payload values, including families like `0x00003338`, `0x000004BA`, `0x0003C258`, `0x0006F458`, and small values such as `0x000001F9`. `0x03E` is often paired before `0x03F` in later blocks. `0x0EF` and `0x0EE` appear to switch broader table banks or modes. Marker-looking constants such as `0x80010000`, `0x90010001`, `0x90020002`, `0xA0000000`, `0xB0000000`, and `0x40000000` are interleaved with register writes, so the consumer must distinguish normal register addresses from conditional/table-control commands.

The integration role is hardware initialization or calibration data for the RTL8852A wireless device. Order is significant: the repeated pattern selects an index via `0x033`, applies condition markers for multiple variants/paths, writes one or more values, and closes with `0xA0000000`/`0xB0000000`-style markers. Because the chunk starts and ends mid-initializer, the enclosing array type, table name, and parser are not visible.

Risks are mostly data-table risks: magic constants are opaque, duplicated sequences are easy to corrupt, and a single wrong value can change RF/PHY behavior without any compiler warning. Structural mistakes such as a missing brace or swapped `{addr, val}` ordering would break compilation or table replay. Runtime safety depends on the unseen parser correctly handling these marker opcodes and not treating them as raw hardware registers.

Study notes: treat this as generated or vendor-supplied calibration/configuration data, not algorithmic C. To understand it, inspect the surrounding declaration for the table name and the rtw89 table-loading code that defines the control-marker semantics. Useful anchors are the bank switches `0x0EF`/`0x0EE`, the repeated `0x033` index ranges, and value clusters like `0x33xx`, `0x04xx`, `0x3cxxx`, `0x6fxxx`, and low numeric gain-like sequences.

### Chunk 5: `chunk-d13a864f57ad-00005-of-00007`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`

This chunk is a partial view of a very large C initializer containing two-word entries of the form `{address_or_token, value}`. No declaration name, type, includes, or consuming functions are visible here; the chunk starts and ends inside the initializer. The file path and data shape indicate this is hardware table data for Realtek `rtw89` RTW8852A support, most likely consumed by driver table-loading code elsewhere.

Important visible configuration is dominated by register-like writes to low addresses such as `0x033`, `0x03C`, `0x03D`, `0x03E`, `0x03F`, `0x0EC`, `0x0EE`, and `0x0EF`, plus many high-bit control entries such as `0x80010000`, `0x90010001`, `0x90020002`, `0xA0000000`, `0xB0000000`, and repeated `{0x40000000, 0x00000000}`. The recurring pattern is: select an index via `0x033`, enter conditional/path-specific blocks via the high-bit tokens, then write payload values mainly through `0x03F`. The chunk shows large sweeps over index values, including `0x33` through `0x87`, then another table-like phase after `0x0EE`/`0x0EF` toggles with wider `0x03F` values such as `0x00003BEF`, `0x000039EF`, and `0x00000813`.

Dependencies are implicit rather than visible: this data requires a table interpreter that understands the high-bit pseudo-addresses/control tokens and knows when ordinary entries are hardware register writes. The repeated duplicated blocks for suffixes `...01` and `...02` suggest per-path or per-condition programming, but the exact dimensions are not defined in this chunk.

Integration role: the chunk is not executable logic itself; it is ABI/hardware-facing configuration data. Ordering is part of the contract. Entries like `0x0EE`, `0x0EF`, then indexed `0x033`/`0x03F` writes likely configure a selected register bank or table window, so consumers must preserve sequence exactly.

Risks: nearly all semantics are encoded as magic constants, so review by normal C reasoning is weak. A single transposed value, missing control token, or reordered selector/data pair could silently alter device behavior. The chunk boundary cuts off the final entry at `{0x0EC, 0x`, so this view cannot validate initializer completeness or surrounding symbol/type correctness. Study this file alongside the table parser and any generator/source spreadsheet if available; otherwise treat edits as hardware calibration changes requiring device-level validation.

### Chunk 6: `chunk-d13a864f57ad-00006-of-00007`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`

This chunk is a data-heavy portion of the Realtek `rtw89` RTL8852A wireless driver table file. It contains register programming tables and transmit-power calibration/regulatory tables used by driver initialization and PHY/RF power management. The visible code is almost entirely `static const` data, not executable logic.

Important symbols visible:

- `rtw89_8852a_phy_nctl_regs[]`: array of `struct rtw89_reg2_def` register/value pairs. It programs PHY/NCTL-related registers, including large zero-filled address ranges from roughly `0x8d00` through `0x94bc`, followed by microcode-like packed values in the `0x8500` range.
- `rtw89_8852a_txpwr_byrate[]`: array of `struct rtw89_txpwr_byrate_cfg` entries. It defines per-rate transmit-power offsets or base values using compact packed constants such as `0x50505050`, `0x484c5050`, and `0x34383c40`.
- `_txpwr_track_delta_swingidx_*`: temperature/power tracking delta swing index tables for 2.4 GHz and 5 GHz, split by path/group suffixes such as `5ga`, `5gb`, `2ga`, `2gb`, CCK variants, and positive/negative compensation (`_p`, `_n`).
- `rtw89_8852a_txpwr_lmt_2g`: large multidimensional `s8` transmit-power limit table indexed by bandwidth, number of transmit chains, rate-section limit group, beamforming state, regulatory domain, and 2 GHz channel.
- `rtw89_8852a_txpwr_lmt_5g`: beginning of the analogous 5 GHz power limit table; the chunk ends mid-initializer.

Dependencies are mostly type and enum contracts defined elsewhere: `struct rtw89_reg2_def`, `struct rtw89_txpwr_byrate_cfg`, `DELTA_SWINGIDX_SIZE`, `RTW89_2G_BW_NUM`, `RTW89_5G_BW_NUM`, `RTW89_NTX_NUM`, `RTW89_RS_LMT_NUM`, `RTW89_BF_NUM`, `RTW89_REGD_NUM`, `RTW89_2G_CH_NUM`, `RTW89_5G_CH_NUM`, and regulatory-domain constants such as `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_UKRAINE`, `RTW89_MEXICO`, `RTW89_CN`, `RTW89_QATAR`, and `RTW89_UK`.

The leading visible table fragment appears to be another register-programming sequence using sentinel/control-looking entries such as `0x80010000`, `0x90010001`, `0xA0000000`, `0xB0000000`, and repeated register writes to addresses like `0x033`, `0x03F`, `0x06E`, `0x06F`, `0x087`, and `0x0EF`. Because the chunk begins mid-array, its symbol name and exact consumer are not visible. The repeated patterns suggest conditional or band/channel/path-specific programming blocks, but the exact interpreter semantics are defined outside this chunk.

Integration role: these tables are likely consumed by generic `rtw89` table loaders and power-limit lookup code for RTL8852A. The register tables provide hardware bring-up/calibration state, while the power tables constrain per-rate and per-regulatory-domain transmit power. The multidimensional designated initializers make sparse regulatory tables explicit without procedural code.

Risks and maintenance concerns:

- The table shape is tightly coupled to enum order and dimension constants. Reordering `RTW89_*` enums or changing channel counts would silently reinterpret many entries unless all tables are regenerated together.
- Values like `127` appear frequently as a sentinel or maximum/default-like limit, but the chunk does not define its meaning.
- Large blocks of magic register values are opaque; mistakes are hard to review manually and require hardware validation.
- The visible 5 GHz table is truncated mid-entry, so no complete assessment of its coverage is possible from this chunk.
- Sparse designated initializers mean unspecified entries become zero; for power limits, zero may be meaningful and could differ from an intentional “unset” sentinel.

Study notes:

- Treat this file as hardware calibration/regulatory data, not algorithmic code.
- When tracing behavior, start from the loader functions that consume `rtw89_reg2_def`, `rtw89_txpwr_byrate_cfg`, and `rtw89_8852a_txpwr_lmt_*`.
- For regulatory analysis, decode indices in order: bandwidth -> NTX -> rate section -> beamforming -> regulatory domain -> channel.
- For ABI/binary-tooling work, the main concern is preserving array dimensions, signed `s8` interpretation, designated initializer indices, and packed 32-bit register/value constants exactly.

### Chunk 7: `chunk-d13a864f57ad-00007-of-00007`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`

This chunk is the tail of a Realtek `rtw89` 8852A PHY/table source file. The visible code is almost entirely static calibration and regulatory transmit-power data, plus exported table descriptors that bind those arrays into the driver’s PHY/RFE configuration path.

Important visible symbols:

- `rtw89_8852a_txpwr_lmt_5g`: preceding initializer tail, a large 5 GHz transmit-power limit table indexed by multiple dimensions including band/channel grouping, TX count, bandwidth/beamforming-like selectors, regulatory domain, and 5 GHz channel index.
- `rtw89_8852a_txpwr_lmt_ru_2g`: 2.4 GHz resource-unit transmit-power limit table with shape `[RTW89_RU_NUM][RTW89_NTX_NUM][RTW89_REGD_NUM][RTW89_2G_CH_NUM]`.
- `rtw89_8852a_txpwr_lmt_ru_5g`: 5 GHz resource-unit transmit-power limit table with shape `[RTW89_RU_NUM][RTW89_NTX_NUM][RTW89_REGD_NUM][RTW89_5G_CH_NUM]`.
- `rtw89_8852a_phy_bb_table`, `rtw89_8852a_phy_radioa_table`, `rtw89_8852a_phy_radiob_table`, `rtw89_8852a_phy_nctl_table`: exported `struct rtw89_phy_table` descriptors that expose register arrays from earlier in the file. `radioa` and `radiob` set `rf_path` to `RF_PATH_A` and `RF_PATH_B`; BB/NCTL mark RF path as “don’t care”.
- `rtw89_8852a_byr_table`: static `struct rtw89_txpwr_table` wrapping `rtw89_8852a_txpwr_byrate` and using `rtw89_phy_load_txpwr_byrate`.
- `rtw89_8852a_trk_cfg`: exported transmit-power tracking configuration, mapping temperature/power tracking delta swing index arrays for 2 GHz, 5 GHz, path A/B, positive/negative deltas, and CCK-specific 2 GHz tables.
- `rtw89_8852a_dflt_parms`: exported default RFE parameters tying by-rate power data and 2 GHz/5 GHz limit tables into `.rule_2ghz` and `.rule_5ghz`.

Dependencies visible in this chunk are mostly driver-local types/macros: `s8`, `ARRAY_SIZE`, `RTW89_*` dimension/regulatory constants, `RF_PATH_A/B`, `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, `struct rtw89_txpwr_track_cfg`, `struct rtw89_rfe_parms`, and `rtw89_phy_load_txpwr_byrate`. The actual register arrays and earlier power tables are referenced but not visible here.

Integration role: this file acts as immutable chip-specific data for RTL8852A. Runtime PHY initialization can consume the exported PHY table descriptors to program BB/RF/NCTL registers, while power-control code can consume `rtw89_8852a_dflt_parms` and `rtw89_8852a_trk_cfg` to apply by-rate, regulatory, RU, and temperature-compensation limits.

Risks and maintenance notes:

- The multidimensional designated initializers are dense and easy to mis-index. Any change requires matching the exact semantic order of dimensions defined elsewhere.
- Values like `127` appear repeatedly as a sentinel or special maximum/disabled value, but this chunk does not define its meaning. Treat it as table data unless confirmed in the consuming code.
- Sparse initialization means unspecified entries default to zero. That may be intentional, but accidental omissions could silently reduce power or alter regulatory behavior.
- Regulatory-domain entries differ by channel and RU/NTX combination; copy/paste mistakes would be hard to detect by inspection.
- Because these are `s8` tables, all values must remain within signed 8-bit range. The visible max `127` is exactly the signed maximum.

Study notes: read this chunk as data wiring, not algorithmic logic. The most important learning path is to map each array dimension macro to its enum meaning, then inspect the consumers of `.lmt`, `.lmt_ru`, `.byr_tbl`, and `rtw89_txpwr_track_cfg` to understand how channel index, regulatory domain, TX path count, and RU selection become final transmit-power limits.
