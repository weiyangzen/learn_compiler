# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/lmedm04.h

Source group: `group-002248-060a57e63bdd`
Grouped report: `Docs/researches/groups/group-002248-060a57e63bdd_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/lmedm04.h`
- Purpose: local protocol/header companion for `lmedm04.c`.
- Important symbols: command byte macros for stream/PID/LNB control (`LME_ST_ON_W`, `LME_ZERO_PID`, `LME_ALL_PIDS`, `LME_VOLTAGE_L/H`, `LNB_ON/OFF`) and the `s7395_inittab[]` register init script for STV0288-based hardware.
- Integration role: supplies opaque command payloads consumed directly by USB control helpers and the demod config structure in `lmedm04.c`.
- Risks: almost all content is hardware magic with no validation layer; changing byte order or terminators would break device protocol silently.
- Study notes: this file captures the driver’s vendor protocol contract more than C abstractions.
