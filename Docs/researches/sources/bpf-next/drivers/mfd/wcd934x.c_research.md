# Research: sources/bpf-next/drivers/mfd/wcd934x.c

Source group: `group-002297-196fcff7733e`
Grouped report: `Docs/researches/groups/group-002297-196fcff7733e_research.md`

## `sources/bpf-next/drivers/mfd/wcd934x.c`
Purpose: Slimbus MFD core for Qualcomm WCD934x audio codec hardware. It powers the device, initializes a ranged regmap, sets up regmap-backed IRQs, and registers codec/GPIO/SoundWire child devices.

Important symbols/configuration:
- `wcd934x_devices[]` creates children `wcd934x-codec`, `wcd934x-gpio`, and `wcd934x-soundwire`.
- `WCD934X_REGMAP_IRQ_REG` macro expands concise `regmap_irq` entries with edge-both trigger metadata.
- `wcd934x_regmap_irq_chip` maps status/mask/ack/config registers for four interrupt register banks.
- `wcd934x_ranges[]` and `wcd934x_regmap_config` define a windowed 16-bit-address/8-bit-value regmap using selector register paging.
- `wcd934x_bring_up()` reads chip ID bytes, logs them, and writes a fixed power/reset startup sequence.
- `wcd934x_slim_status_up()` performs regmap init on SLIMbus status-up, then bring-up, IRQ chip registration, and MFD child creation.

Dependencies and integration role:
- Depends on SLIMbus, clocks, regulators, optional reset GPIO, regmap, OF IRQ lookup, and MFD core.
- Parent driver owns power and interrupt infrastructure; codec/GPIO/SoundWire functionality is delegated to children created only after SLIM link-up.

Risks:
- In `wcd934x_slim_probe()`, the `of_irq_get()` failure path calls `dev_err_probe(ddata->dev, ...)` before `ddata->dev` is assigned; only `dev` is initialized there.
- `regulator_bulk_get()` / `regulator_bulk_enable()` are non-devm and only explicitly disabled on one error path plus remove.
- `wcd934x_bring_up()` ignores return values from most `regmap_write()` calls.
- `SLIM_DEVICE_STATUS_DOWN` only removes MFD children; it does not visibly tear down IRQ chip or regmap state here.

Study notes:
- Status-driven initialization is central: actual register access and child enumeration happen on `SLIM_DEVICE_STATUS_UP`, not in `.probe()`.
- The ranged regmap is the key hardware abstraction for understanding all downstream WCD934x drivers.
