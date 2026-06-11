# Research: sources/bpf-next/drivers/leds/trigger/ledtrig-pattern.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/trigger/ledtrig-pattern.c`
- Purpose: General pattern trigger supporting software timer patterns, high-resolution software patterns, and hardware patterns via LED driver callbacks.
- Important symbols/config: `struct pattern_trig_data`, `enum pattern_type`, sysfs attrs `pattern`, `hr_pattern`, `hw_pattern`, `repeat`, `MAX_PATTERNS`.
- Dependencies/integration: software mode uses `timer_list` or `hrtimer`; hardware mode calls `led_cdev->pattern_set()`/`pattern_clear()` when provided by the LED driver.
- Risks/study notes: parsing and runtime state are mutex-protected but complex; hardware-pattern support is sanitized only by checking that `pattern_set` and `pattern_clear` are both present.
