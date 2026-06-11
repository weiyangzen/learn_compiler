# Research: sources/bpf-next/drivers/media/v4l2-core/tuner-core.c

Source group: `group-002270-5c21896a6431`
Grouped report: `Docs/researches/groups/group-002270-5c21896a6431_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/tuner-core.c`
Purpose: legacy-style generic I2C tuner glue that autodetects tuner chips, attaches the right frontend helper, exposes V4L2 subdev tuner/video ops, and manages analog TV/radio mode/frequency state. Key symbols are `struct tuner`, `set_type()`/`tuner_probe()` for attach logic, `set_mode()`/`set_freq()`/`set_tv_freq()`/`set_radio_freq()` for runtime control, `tuner_fixup_std()` for modprobe-driven standard coercion, and the V4L2 subdev ops tables plus PM hooks. Dependencies include I2C, DVB frontend/tuner ops, many specific tuner attach helpers (`tda829x`, `tea5767`, `xc2028`, `xc5000`, `tda18271`, `xc4000`, etc.), and optional media-controller pad/entity setup. Integration role: it bridges older tuner hardware into the V4L2 subdevice model and multiplexes radio/TV semantics across shared or split tuner devices on an adapter. Risks/study notes: chip detection is heuristic and address-based, some initialization paths do raw I2C writes before attach, mode masking governs whether commands are ignored or put the tuner into standby, and module parameters materially affect behavior and user-visible standard/frequency ranges.
