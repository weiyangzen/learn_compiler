# Research: sources/bpf-next/drivers/usb/isp1760/isp1760-core.h

Source group: `group-003442-040caffcd925`
Grouped report: `Docs/researches/groups/group-003442-040caffcd925_research.md`

## `sources/bpf-next/drivers/usb/isp1760/isp1760-core.h`
Purpose: shared core declarations and small helpers for the ISP1760 family.

Important symbols/configuration:
- `ISP1760_FLAG_*` defines board/chip quirks and capabilities: bus width, peripheral enable, analog overcurrent, polarity bits, ISP1761/1763 identification, edge-triggered IRQ, 8-bit bus.
- `struct isp1760_device` contains the parent `device`, device flags, optional reset GPIO, and embedded host/device controller state (`isp1760_hcd`, `isp1760_udc`).
- Inline helpers wrap `regmap_field_read/write` and `regmap_read/write`.

Dependencies/integration:
- Included by host/device/glue code.
- Pulls in both `isp1760-hcd.h` and `isp1760-udc.h`, making it the common umbrella header.

Risks:
- `isp1760_field_set()` writes `0xFFFFFFFF` to a regmap field; this relies on regmap-field masking semantics.
- The flag scheme uses “atypical case” bits, so zero means default hardware wiring.

Study notes:
- This header defines the board-configuration contract between platform/PCI glue and core init.
