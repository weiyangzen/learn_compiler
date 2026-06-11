# Research: sources/bpf-next/drivers/media/dvb-frontends/nxt6000_priv.h

Source group: `group-002119-92436004e0fa`
Grouped report: `Docs/researches/groups/group-002119-92436004e0fa_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/nxt6000_priv.h`
Private register/bitfield map for NXT6000. It defines almost every address and bit mask touched by `nxt6000.c`, including OFDM, AGC, BER, TPS, tuner I2C gate, and debug-format registers. Its integration role is enabling readable register programming instead of raw literals. Risks/study notes: a few duplicate aliases exist, comments show historical aliasing, and correctness of the driver depends heavily on these symbolic bit masks matching silicon documentation.
