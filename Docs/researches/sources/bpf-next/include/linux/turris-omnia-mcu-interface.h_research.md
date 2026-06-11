# Research: sources/bpf-next/include/linux/turris-omnia-mcu-interface.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/turris-omnia-mcu-interface.h`
- Purpose: protocol constants and inline transport helpers for the Turris Omnia MCU I2C command interface.
- Important symbols/configuration: large enums for command IDs, flashing subcommands, status bits, features, extended status/control bits, interrupt bits, LED-mode/state encodings, poweroff/USB OVC settings. Inline I/O helpers marshal scalar reads/writes over `omnia_cmd_write_read()`.
- Dependencies: bitfield/bitops, types, unaligned access, byteorder, `struct i2c_client`.
- Integration role: canonical command/bitfield contract shared by MCU drivers and client subsystems interacting with the board controller.
- Risks: feature gating is extensive and encoded only in comments; many commands are only valid for certain firmware feature bits or I2C addresses. Reply-length computation for sparse bitmasks relies on `__fls(mask)` and an `interleaved` mode parameter, so misuse can truncate reads.
- Study notes: helpers consistently use little-endian packing via `put_unaligned_le*` and `le*_to_cpu`; `omnia_cmd_read_bits()` is the main convenience wrapper for status-bit queries.
