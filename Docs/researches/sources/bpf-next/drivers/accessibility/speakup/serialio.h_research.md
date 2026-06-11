# Research: sources/bpf-next/drivers/accessibility/speakup/serialio.h

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/serialio.h`
- Purpose: declarations and constants for the direct-serial backend.
- Important symbols/config: `struct old_serial_port`, timeout constants `SPK_SERIAL_TIMEOUT`, `SPK_XMITR_TIMEOUT`, `SPK_CTS_TIMEOUT`, tty scan bounds `SPK_LO_TTY`/`SPK_HI_TTY`, `NUM_DISABLE_TIMEOUTS`, and `spk_serial_tx_busy()`.
- Dependencies: Linux serial headers and `speakup_info.port_tts`.
- Integration role: shared ABI between `serialio.c` and synth drivers that use `spk_serial_io_ops`.
- Risks: comment explicitly calls the driver “broken”; `spk_serial_tx_busy()` hardwires register access through global port state.
- Study notes: this file carries hardware-facing policy knobs more than abstract interfaces.
