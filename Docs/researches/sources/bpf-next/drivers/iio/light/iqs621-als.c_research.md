# Research: sources/bpf-next/drivers/iio/light/iqs621-als.c

Source group: `group-001953-9f37a77d94d5`
Grouped report: `Docs/researches/groups/group-001953-9f37a77d94d5_research.md`

## `sources/bpf-next/drivers/iio/light/iqs621-als.c`
- Purpose: platform child driver for Azoteq IQS621/622 light/proximity functionality layered on top of the `iqs62x` MFD core, mainly translating core events into IIO events and exposing raw/proximity/light registers.
- Important symbols/config: `iqs621_als_private` caches event enable states and threshold bytes; `iqs621_als_init()` writes threshold registers and unmasks the relevant global event bits; `iqs621_als_notifier()` consumes core notifications and emits IIO events for light threshold, range changes, and IQS622 proximity.
- Dependencies/integration: requires the parent `iqs62x_core`, its `regmap`, device descriptor masks/register addresses, and blocking notifier chain; channels differ for IQS621 vs IQS622 based on `prod_num`.
- Risks/study notes: the read path is register-centric and the event path is notifier-centric, so correct core event delivery is essential; proximity threshold handling on IQS622 dynamically switches between “prox” and “touch” threshold registers based on the requested value range, which changes effective resolution and should be remembered during debugging.
