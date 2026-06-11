# Research: sources/bpf-next/drivers/iio/adc/ad7091r-base.h

Source group: `group-001926-ecca9d7209e2`
Grouped report: `Docs/researches/groups/group-001926-ecca9d7209e2_research.md`

## `sources/bpf-next/drivers/iio/adc/ad7091r-base.h`
- Purpose: shared ABI/header contract for AD7091R drivers, defining register layout, bit helpers, common state structs, mode enum, channel macro, and probe/helper exports.
- Important symbols/config: `AD7091R_CHANNEL()` standardizes voltage channel descriptors; `ad7091r_state` holds regmap, optional GPIOs, optional regulator, chip callbacks, mode, and SPI transfer scratch buffers; `ad7091r_chip_info` abstracts per-variant channel count, channel-ID extraction, default Vref, and mode switching.
- Dependencies/integration: consumers are the I2C/SPI variant drivers plus any regmap config that uses `ad7091r_writeable_reg()`/`ad7091r_volatile_reg()`; exported symbol namespace is `IIO_AD7091R`.
- Risks/study notes: the header makes the base layer highly callback-driven, so most behavior differences live in per-chip `set_mode()` and regmap-init hooks; `ad7091r_state.lock` is part of the contract but visible users must remember to initialize it, and the base probe currently does not.
