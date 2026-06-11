# Research: sources/bpf-next/drivers/media/radio/radio-sf16fmi.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-sf16fmi.c`
- Purpose: ISA/ISAPnP driver for SF16-FMI/FMP/FMD cards using an LM7000 tuner synthesizer.
- Key symbols/config: `struct fmi`, `fmi_set_pins()` is the LM7000 callback, `fmi_getsigstr()` performs the signal-strength probe, `fmi_set_freq()` clamps and rounds to the hardware step size, module params `io` and `radio_nr`.
- Dependencies/integration: depends on `lm7000_set_freq()`, old ISA PnP APIs, raw I/O ports, and standard V4L2 control/event handling.
- Risks/study notes: single global device state; probe path mixes manual port probing with PnP attach/activate; `fmi_getsigstr()` sleeps while holding the device mutex, so signal reads can block other operations noticeably.
