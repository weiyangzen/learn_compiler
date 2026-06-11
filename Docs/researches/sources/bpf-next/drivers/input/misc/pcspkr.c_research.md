# Research: sources/bpf-next/drivers/input/misc/pcspkr.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/pcspkr.c`
- Purpose: Standard PC speaker beeper driver exposing `EV_SND` through PIT channel 2 programming.
- Important symbols/config: `pcspkr_event()` handles `SND_BELL`/`SND_TONE`, uses `PIT_TICK_RATE`, I/O ports `0x43/0x42/0x61`, and the global `i8253_lock`.
- Dependencies: x86 PIT/i8253 support, raw I/O port access, input core, platform driver.
- Integration role: `probe()` allocates/registers a synthetic input device; event callback directly manipulates the PIT and speaker gate bits; remove/suspend/shutdown always silence the speaker.
- Risks: Hardware-specific and nonportable by design. No validation beyond sound-event type/code.
- Study notes: This is the reference “speaker as input sound device” implementation. The event path is synchronous and entirely register-level.
