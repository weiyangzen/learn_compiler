# Research: sources/bpf-next/include/linux/hex.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/hex.h`
- Purpose: hexadecimal/binary conversion helpers and MAC string parsing.
- Important symbols/config: lookup tables `hex_asc` / `hex_asc_upper`, nibble macros, inline byte packers `hex_byte_pack()` / `_upper()`, converters `hex_to_bin()`, `hex2bin()`, `bin2hex()`, and `mac_pton()`.
- Dependencies/integration: tiny utility header used widely for encoding/decoding textual hex and MAC addresses.
- Risks: `hex2bin()` is marked `__must_check`; callers must handle invalid input from `hex_to_bin()`/`mac_pton()`.
- Study notes: inline packers are optimized for sequential buffer writes and avoid formatting overhead.
