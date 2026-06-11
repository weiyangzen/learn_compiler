# Research: sources/bpf-next/drivers/media/rc/rc-core-priv.h

Source group: `group-002233-ed6df311584e`
Grouped report: `Docs/researches/groups/group-002233-ed6df311584e_research.md`

## `sources/bpf-next/drivers/media/rc/rc-core-priv.h`
- Purpose: private internal header for `rc-core` raw-event processing, decoder state, encoder helpers, and optional LIRC/BPF integration.
- Important symbols: `RC_DEV_MAX`, `MAX_IR_EVENT_SIZE`, `struct ir_raw_handler` (decoder/encoder plug-in interface), and `struct ir_raw_event_ctrl` (per-device raw FIFO, thread, timers, previous/current events, and protocol-specific decoder state machines).
- Decoder infrastructure: `ir_raw_event_ctrl` conditionally embeds state for NEC, RC5, RC6, Sony, JVC, Sanyo, Sharp, MCE keyboard, XMP, iMON, and RCMM based on Kconfig options.
- Helper APIs: margin tests (`geq_margin`, `eq_margin`), transition detection, duration reduction, event classification, and raw encoder helpers for Manchester, pulse-distance, and pulse-length formats.
- Integration role: this is the internal contract between `rc-main.c`, `rc-ir-raw.c`, protocol decoders/encoders, LIRC support, and optional BPF sample delivery.
- Risks: large feature surface is hidden behind build-time conditionals, so structure layout and behavior vary by config; helpers like `ir_raw_gen_pulse_space()` rely on callers managing buffer pointers and sizes correctly.
- Study notes: understand `struct ir_raw_handler` first, then `struct ir_raw_event_ctrl`; the conditional inline stubs under `CONFIG_LIRC` and `CONFIG_BPF_LIRC_MODE2` show how optional subsystems are isolated.
