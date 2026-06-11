# Research: sources/bpf-next/drivers/usb/isp1760/isp1760-core.c

Source group: `group-003442-040caffcd925`
Grouped report: `Docs/researches/groups/group-003442-040caffcd925_research.md`

## `sources/bpf-next/drivers/usb/isp1760/isp1760-core.c`
Purpose: chip-family core for ISP1760/1761/1763, providing hardware initialization, regmap/regfield definitions, memory-layout metadata, and top-level register/unregister orchestration for HCD and UDC.

Important symbols/configuration:
- `isp1760_init_core()` performs reset, bus-width/polarity setup, ISP1761 IRQ sharing setup, and OTG-control programming.
- Two payload memory layouts:
  - `isp176x_memory_conf` for ISP1760/1761
  - `isp1763_memory_conf` for ISP1763
- Large `reg_field` tables map symbolic field enums from `isp1760-regs.h` to chip-specific register bit ranges for HCD and UDC.
- `isp1760_register()`:
  1. checks whether HCD/UDC are actually enabled in the build/runtime
  2. allocates `struct isp1760_device`
  3. maps MMIO
  4. creates host/device regmaps and regmap fields
  5. selects memory layout
  6. initializes core hardware
  7. registers HCD and optionally UDC
- `isp1760_set_pullup()` toggles the device-controller DP pull-up through regfields.

Dependencies/integration:
- Depends on `isp1760-core.h`, `isp1760-hcd.h`, `isp1760-udc.h`, `isp1760-regs.h`, GPIO, regmap, and USB core.
- It is called from bus glue in `isp1760-if.c`.

Risks:
- Chip behavior differences are encoded in large tables; field/register mismatches would be catastrophic and hard to debug.
- UDC is considered enabled for ISP1761/1763 based on flags; actual build-time support is checked separately.
- Core init hardcodes some ISP1761 interrupt/OTG behavior rather than negotiating runtime role.

Study notes:
- This file is the central “silicon description”.
- To understand later HCD/UDC code, first map the field enums here to the register constants in `isp1760-regs.h`.
