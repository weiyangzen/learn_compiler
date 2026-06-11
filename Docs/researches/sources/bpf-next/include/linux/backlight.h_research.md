# Research: sources/bpf-next/include/linux/backlight.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/backlight.h`
- Purpose: kernel backlight class interface and core-facing driver contract.
- Important symbols: enums `backlight_update_reason`, `backlight_type`, `backlight_scale`; `struct backlight_ops` with `update_status`, optional `get_brightness`, optional `controls_device`; `struct backlight_properties`; `struct backlight_device`; helpers `backlight_update_status`, `backlight_enable`, `backlight_disable`, `backlight_is_blank`, `backlight_get_brightness`.
- Dependencies: generic device model, mutexes, optional OF support, config gating for class-device reachability.
- Integration role: display/backlight drivers register a backlight device with ops and property defaults; userspace talks via sysfs, while the core handles state transitions and blank notifications.
- Risks: locking is split between `update_lock` and `ops_lock`; drivers are told not to use them directly. `backlight_get_brightness()` intentionally returns 0 when blanked, so code that wants raw requested brightness must use `props.brightness` instead.
- Study notes: the header docs are unusually complete. The key contract is that `update_status()` should consult `backlight_is_blank()` and treat `props.max_brightness` as immutable post-registration.
