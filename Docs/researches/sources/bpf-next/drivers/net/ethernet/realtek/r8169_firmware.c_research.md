# Research: sources/bpf-next/drivers/net/ethernet/realtek/r8169_firmware.c

Source group: `group-002630-b89e7fa66ad1`
Grouped report: `Docs/researches/groups/group-002630-b89e7fa66ad1_research.md`

## `sources/bpf-next/drivers/net/ethernet/realtek/r8169_firmware.c`
- Purpose: validates and executes Realtek PHY/microcontroller firmware scripts used by the `r8169` family.
- Important symbols: `struct fw_info` describes the optional wrapped firmware format; `rtl_fw_request_firmware()` loads and validates; `rtl_fw_format_ok()` accepts either wrapped or raw opcode streams; `rtl_fw_data_ok()` bounds-checks jumps/skips; `rtl_fw_write_firmware()` interprets the mini instruction set (`PHY_READ`, `PHY_WRITE`, `PHY_MDIO_CHG`, `PHY_DELAY_MS`, etc.).
- Dependencies/integration: depends on `struct rtl_fw` callbacks from `r8169_firmware.h` and firmware loading APIs. It switches between normal PHY MDIO access and MAC MCU access at runtime based on `PHY_MDIO_CHG`.
- Risks: firmware is effectively executable bytecode; validation is critical because the interpreter supports backward jumps (`PHY_BJMPN`) and relative skips. The wrapped format uses whole-file checksum==0 semantics, so corrupted packaging is rejected early.
- Study notes: `magic == 0` means “wrapped header present”; nonzero `magic` falls back to legacy raw-opcode firmware with version string derived from filename.
