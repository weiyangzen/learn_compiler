# Research: sources/bpf-next/include/sound/ac97/codec.h

Source group: `group-003848-5dae3e15f13d`
Grouped report: `Docs/researches/groups/group-003848-5dae3e15f13d_research.md`

## `sources/bpf-next/include/sound/ac97/codec.h`
This is the newer AC97 codec bus/device-driver API. Important symbols are the ID construction macros (`AC97_ID`, `AC97_DRIVER_ID`), matching table entry `struct ac97_id`, device object `struct ac97_codec_device`, driver object `struct ac97_codec_driver`, the cast helpers, registration functions guarded by `CONFIG_AC97_BUS_NEW`, and simple drvdata/platform-data accessors. Dependencies are generic device core plus an external AC97 controller/clock, and the integration role is to model codecs as devices hanging off an AC-link controller so codec drivers can bind by vendor ID. Risks/study notes: the comment describing match semantics is easy to misread, and registration stubs return success/no-op when the bus is disabled, so higher layers must not assume probe will actually happen.
