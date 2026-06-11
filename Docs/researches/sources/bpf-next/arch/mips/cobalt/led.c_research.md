# Research: sources/bpf-next/arch/mips/cobalt/led.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cobalt/led.c`
- Purpose: registers board-specific LED platform devices for Qube vs RaQ systems.
- Important symbols: resource `0x1c000000`; board switch on `cobalt_board_id`; device names `"cobalt-qube-leds"` and `"cobalt-raq-leds"`.
- Dependencies/config: `cobalt.h` for board IDs.
- Integration role: selects the correct LED driver binding based on detected board model.
- Risks: only two naming branches; unknown board IDs fall into the RaQ path.
- Study notes: board ID is treated as runtime platform identity, not build-time config.
