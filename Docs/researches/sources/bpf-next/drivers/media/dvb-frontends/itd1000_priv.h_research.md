# Research: sources/bpf-next/drivers/media/dvb-frontends/itd1000_priv.h

Source group: `group-002116-f424c0d2916d`
Grouped report: `Docs/researches/groups/group-002116-f424c0d2916d_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/itd1000_priv.h`
Internal register/state header for ITD1000, defining `struct itd1000_state` and the register enum used throughout the driver. Its most important detail is the `shadow[256]` array used to work around an incapable I2C controller during reads. Study note: this file effectively documents the private register namespace; the many `RESERVED_*` entries reflect reverse-engineered or partially understood hardware behavior.
