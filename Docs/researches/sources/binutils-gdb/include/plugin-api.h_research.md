# Research: sources/binutils-gdb/include/plugin-api.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/plugin-api.h`
- Purpose: external linker-plugin ABI for binutils/gold/ld plugin ecosystems.
- Important symbols: status/version/output enums; core structs `ld_plugin_input_file`, `ld_plugin_symbol`, `ld_plugin_section`, `ld_plugin_tv`; many callback typedefs for registration, symbol exchange, section inspection/reordering, and API negotiation.
- ABI detail: `struct ld_plugin_symbol` packs four 1-byte fields in endian-dependent order to preserve older ABI layout; endian detection logic sets `PLUGIN_{LITTLE,BIG,PDP}_ENDIAN`.
- Integration role: plugins implement `ld_plugin_onload`, walk the transfer vector, register handlers, then communicate claimed files/symbols/sections back to the linker.
- Dependencies: stdint/inttypes/sys types and platform endian headers; correctness depends on matching linker/plugin compile assumptions.
- Risks/study notes: this is a strict ABI header, so field order, enum values, and tag ordering are compatibility-sensitive; comments restrict when certain callbacks may be called; some APIs are versioned (`claim_file_v2`, `get_symbols_v3`, `add_symbols_v2`) so plugins must negotiate carefully rather than assuming latest support.
