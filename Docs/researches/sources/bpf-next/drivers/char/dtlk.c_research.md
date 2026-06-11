# Research: sources/bpf-next/drivers/char/dtlk.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/dtlk.c`
- Purpose: Legacy driver for the DoubleTalk PC speech synthesizer, mapping TTS output, LPC index reads, and interrogation/status ioctls onto Unix stream I/O.
- Important symbols: `dtlk_read()` pulls index markers from LPC port, `dtlk_write()` streams bytes to TTS port with pacing, `dtlk_poll()` uses a timer because hardware has no interrupts, `dtlk_interrogate()` parses device settings into `struct dtlk_settings`.
- Dependencies: Raw ISA I/O (`inb_p/outb_p`), port probing over `dtlk_portlist`, char-device registration, ABI/header from `<linux/dtlk.h>`.
- Integration role: Auto-detects the board at known I/O bases, exposes one minor device, and provides speech/status access for accessibility tooling.
- Risks: `dtlk_busy` is never set, so intended exclusive-open protection is ineffective; many timing loops depend on `loops_per_jiffy`; driver is polling-only and can block for long timeouts; parsing assumes device response format exactly.
- Study notes: `read()` is only valid if indexing support is detected during probe; cleanup says “goodbye” before clearing the device.
