# Research: sources/bpf-next/sound/isa/gus/gus_uart.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/gus_uart.c`
- RawMIDI/UART support for the GF1 MIDI interface.
- Defines RX/TX interrupt handlers, UART reset/open/close/trigger operations, and the ALSA rawmidi device constructor `snd_gf1_rawmidi_new()`.
- Depends on helper macros/functions from `sound/gus.h` (`snd_gf1_uart_stat/get/put/cmd`) and on `uart_cmd_lock` to serialize command/status changes.
- Integration role: board drivers enable it when the card exposes usable MIDI UART; suspend/resume restores handler state and command bits if streams were active.
- Risks/study notes: output trigger includes a polling wait to avoid FIFO lockups; input path explicitly handles framing and overrun counters. Correct handler installation/removal is important because IRQ dispatch is callback-driven.
