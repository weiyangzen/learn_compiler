# Research: sources/bpf-next/sound/ac97/bus.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/ac97/bus.c`
Implements the new AC97 controller/codec bus. Important symbols are controller registration (`snd_ac97_controller_register/unregister`), codec-driver registration, codec discovery (`snd_ac97_bus_scan_one`, `ac97_bus_scan`, `ac97_codec_add`), sysfs reset attributes, PM/clock sequencing, and `ac97_bus_type` with match/probe/remove callbacks. Dependencies include device model, OF matching, runtime PM, clocks, AC97 controller ops, and codec driver ID tables; integration role is the core bus that auto-creates codec devices behind an AC97 controller. Risks/study notes: controller and codec lifetimes are intertwined via device release callbacks, unbound-controller stubs prevent UAF-like dereferences after unregister, and probe/remove must keep PM and clock state balanced.
