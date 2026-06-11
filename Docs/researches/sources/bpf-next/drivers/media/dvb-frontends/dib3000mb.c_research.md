# Research: sources/bpf-next/drivers/media/dvb-frontends/dib3000mb.c

Source group: `group-002110-f149ababf3ba`
Grouped report: `Docs/researches/groups/group-002110-f149ababf3ba_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/dib3000mb.c`
- Purpose: DVB-T demodulator driver for the DiB3000M-B, including tuner-assisted tuning, auto-search, initialization, status/BER/SNR reads, and PID/FIFO control.
- Important symbols: `dib3000mb_set_frontend()` maps DVB properties into demod registers and optionally runs auto-search; `dib3000mb_fe_init()` performs a large default register load; `dib3000mb_get_frontend()` reconstructs TPS parameters; `dib3000mb_attach()` verifies chip IDs and fills `dib_fe_xfer_ops`.
- Dependencies: I2C, DVB frontend core, `dib3000.h`, and the register/tables/macros in `dib3000mb_priv.h`; it also relies on downstream tuner ops via `fe->ops.tuner_ops.set_params`.
- Integration role: exposes a self-contained `dvb_frontend` and also supplies bridge-facing helpers for FIFO/PID/tuner-pass control, which matters for USB designs with constrained transport bandwidth.
- Risks: TPS decoding has an apparent mapping bug where `DIB3000_FEC_5_6` is translated to `FEC_4_5`; many settings are undocumented “UNK” values from the private header; auto-search success handling recursively re-enters `dib3000mb_set_frontend()` after `get_frontend()`, so debugging tune issues requires following both programmed and discovered parameter paths.
- Study notes: sequence selection uses `dib3000_seq[auto_fft][auto_guard][auto_inv]`; initialization defaults to 8 MHz tables and later rewrites bandwidth-specific timing/filter registers once the tuner is configured.
