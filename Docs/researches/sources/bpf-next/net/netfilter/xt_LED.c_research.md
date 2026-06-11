# Research: sources/bpf-next/net/netfilter/xt_LED.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_LED.c`
- Purpose: `LED` target that drives LED triggers on packet matches.
- Key symbols: `struct xt_led_info_internal`, shared trigger list, `led_tg()`, timeout callback, check/destroy reference counting.
- Dependencies: LED trigger subsystem, timer for delayed turn-off, userspace-provided trigger ID in `xt_led_info`.
- Integration role: side-effect target that can pulse or latch LEDs based on `delay`/`always_blink`.
- Risks/study notes: trigger names must be valid NUL-terminated IDs; shared internal trigger objects mean multiple rules can reuse one LED trigger and one timer.
