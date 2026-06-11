# Research: sources/bpf-next/drivers/net/phy/qsemi.c

Source group: `group-002701-099c40b489b5`
Grouped report: `Docs/researches/groups/group-002701-099c40b489b5_research.md`

## `sources/bpf-next/drivers/net/phy/qsemi.c`
- Purpose: minimal driver for the legacy Quality Semiconductor QS6612 PHY.
- Important symbols: custom register definitions for mode/interrupt/PCR registers; `qs6612_config_init()` de-isolates the PHY with a hard-coded PCR write; `qs6612_ack_interrupt()` documents non-self-clearing IRQ semantics; `qs6612_config_intr()` and `qs6612_handle_interrupt()` implement interrupt handling.
- Dependencies: straightforward phylib usage only; no shared helper layer.
- Integration role: registers a single `phy_driver` with init and IRQ support for older hardware.
- Risks: initialization relies on a magic constant explicitly called out by the comment as poorly documented; interrupt clearing depends on ordered reads of multiple registers.
- Study notes: small, self-contained example of a classic C22 PHY driver with custom interrupt semantics.
