# Research: sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-ma35d1.c

Source group: `group-003014-f748f94f3aab`
Grouped report: `Docs/researches/groups/group-003014-f748f94f3aab_research.md`

## `sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-ma35d1.c`
- MA35D1 SoC frontend. It supplies the enormous static `ma35d1_pins[]` table, a register-coordinate-to-pin-number mapping function, the SoC info struct, OF match table, PM wrappers, and a thin probe that delegates to the common `ma35_pinctrl_probe()`.
- The main payload is the `MA35_PIN(...)` table. Each entry binds a Linux pin number to a pin name, MFP register offset/shift, and a list of named mux alternatives such as UART/I2C/SPI/EBI/CAN/LCM/CCAP/RGMII.
- `ma35d1_get_pin_num()` is central to DT integration: `return (offset - 0x80) * 2 + shift / 4;`. Given the common parser’s bank/port-to-offset rules, this is how DT `nuvoton,pins` entries are mapped back to global pin indices.
- Integration role is otherwise minimal: the driver registers on compatible `"nuvoton,ma35d1-pinctrl"` via `arch_initcall()`, then reuses the shared MA35 implementation for all runtime behavior.
- Visible risks: the pin table appears internally inconsistent near the `PN` block. After `PN0..PN7` at pins `202..209`, the file declares `PN10..PN15` at `210..215`, then declares `PN8..PN15` again at `216..223`. That duplicates names and register coordinates, and it conflicts with `ma35d1_get_pin_num()` which maps offset `0xec`/shift `0x8` to pin `218`, not `210`. Those earlier `PN10..PN15` entries look unreachable or misnumbered.
- Study note: this file duplicates a large amount of mux truth in source. Since the common driver programs muxes from DT triples rather than from the per-pin mux list, the static table is best treated as an auditable hardware catalog, not as the sole source of enforcement.
