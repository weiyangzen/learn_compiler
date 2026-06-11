# Research: sources/bpf-next/drivers/leds/uleds.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/uleds.c`
- Purpose: Character-device bridge that lets userspace register a virtual LED and receive kernel brightness changes.
- Important symbols/config: `/dev/uleds` misc device, `struct uleds_device`, `uleds_user_dev`, `uleds_write()` for registration, `uleds_read()`/`poll()` for brightness events.
- Dependencies/integration: registers a `led_classdev` dynamically against the misc device’s backing `struct device`.
- Risks/study notes: registration is one-shot per open file; lifetime is manual even though registration uses devm helpers, so this code is worth reading carefully for unregister ordering.
