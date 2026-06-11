# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/fw.h

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/fw.h`
Purpose: firmware-interface constants, H2C field setters, and public FW helper declarations.

Important symbols/configuration:
- Firmware image geometry: `FW_8192C_SIZE`, address range, page size.
- `IS_FW_HEADER_EXIST()` recognizes expected firmware signatures.
- `SET_H2CCMD_*` macros define the byte-level layout for several small H2C commands.
- Declares public FW helper APIs used by other subsystems.

Dependencies: none beyond base types pulled by includers.

Integration role: compact ABI definition for host-to-firmware command packing.

Risks:
- Setter macros write raw bytes with no bounds checking.
- Header still uses `8192C` naming for a 8723AE path, reflecting shared firmware conventions but adding naming noise.

Study notes: pair each macro with callers in `fw.c` to reconstruct the H2C protocol.
