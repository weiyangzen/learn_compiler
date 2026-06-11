# Research: sources/bpf-next/arch/x86/platform/geode/geode-common.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/geode/geode-common.c`
Shared factory for Geode GPIO-backed restart keys and LEDs using software nodes plus `gpio-keys-polled`/`leds-gpio` platform devices. Important pieces are the static software-node topology, `geode_create_restart_key()`, `geode_create_leds()`, and the `MAX_LEDS` cap; dependencies are generic GPIO/property/platform subsystems rather than board-specific code. Study note: `geode_create_restart_key()` must run before `geode_create_leds()` because it installs the shared `cs5535-gpio` software-node context.
