# Research: sources/bpf-next/drivers/media/tuners/tda827x.c

Source group: `group-002241-0395c63f27cb`
Grouped report: `Docs/researches/groups/group-002241-0395c63f27cb_research.md`

## `sources/bpf-next/drivers/media/tuners/tda827x.c`
Purpose: hybrid attach driver for Philips/NXP TDA827x/TDA827xa tuners, supporting digital and analog modes plus version autodetection. Important symbols: `tda827x_set_std()` picks analog IF presets; `tuner_transfer()` wraps optional demod I2C gating; separate parameter tables and tuning functions exist for original (`tda827xo_*`) and A-suffix (`tda827xa_*`) chips; `tda827x_probe_version()` reads one byte to swap `fe->ops.tuner_ops` from the generic/original ops to XA ops on first init/sleep. Dependencies/integration: uses `dvb_frontend`, `analog_parameters`, optional board callbacks in `tda827x_config`, and LNA control semantics borrowed from `tda8290.h`. Risks: first-call version probing mutates tuner ops at runtime, which is easy to miss when tracing behavior; many tuning sequences are timing-sensitive and full of magic constants; error handling often logs only raw I2C write failures. Study notes: compare the original vs XA tables and sequences; the XA path adds active LNA gain management and different digital maps for DVB-T/C.
