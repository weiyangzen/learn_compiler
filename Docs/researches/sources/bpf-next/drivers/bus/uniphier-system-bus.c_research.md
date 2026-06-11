# Research: sources/bpf-next/drivers/bus/uniphier-system-bus.c

Source group: `group-001080-7cb98b2a28fe`
Grouped report: `Docs/researches/groups/group-001080-7cb98b2a28fe_research.md`

## `sources/bpf-next/drivers/bus/uniphier-system-bus.c`
Purpose: configures Socionext UniPhier system bus controller bank windows from DT `ranges`, then populates child devices once bus decoding is programmed.

Important symbols/configuration: `struct uniphier_system_bus_priv` holds MMIO base and 8 bank descriptors; register programming centers on `UNIPHIER_SBC_BASE` plus per-bank stride; `uniphier_system_bus_add_bank()` normalizes/ranges-aligns each mapping and computes a power-of-two mask; compatible is `socionext,uniphier-system-bus`.

Dependencies: OF range parsing, platform MMIO mapping, and child population via `of_platform_default_populate()`.

Integration role: `probe()` parses each `ranges` entry, converts `bus_addr` high bits into bank number, validates bank uniqueness and 32-bit addressability, checks bank overlap, applies boot-swap correction (`bank0`/`bank1` exchange when hardware indicates swapped CS lines), writes SBC base registers, and then instantiates downstream devices.

Risks: only 8 banks are supported; addresses above `U32_MAX` are rejected; bank enable semantics are hardware-specific and bank0/1 cannot truly be disabled, so dummy `0xffffffff` must be written when unused. Misdescribed DT ranges can cause overlap rejection or incorrect decode windows.

Study notes: the main reasoning is in `uniphier_system_bus_add_bank()` and `uniphier_system_bus_set_reg()`. Resume simply replays register programming, so the driver treats hardware state as non-persistent across suspend.
