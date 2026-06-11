# Research: sources/bpf-next/drivers/media/dvb-frontends/mb86a16_priv.h

Source group: `group-002118-c0071b0fc8c9`
Grouped report: `Docs/researches/groups/group-002118-c0071b0fc8c9_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/mb86a16_priv.h`
- Purpose: private MB86A16 register map and bit definitions.
- Important symbols: register constants for transport output, FEC/AGC, symbol-rate/AFC/DAGC, DiSEqC/tone, status/BER, and monitor registers such as `MB86A16_SIG1`, `MB86A16_STATUS`, `MB86A16_DISTMON`.
- Dependencies/integration: consumed only by the implementation file; keeps magic register addresses out of the public header.
- Risks: naming consistency is imperfect (`Mb86A16_TSOUT_EDGE`, `Mb86A16_FEC_RSEN` differ in capitalization), and many implementation writes still bypass the symbolic names and use raw literals.
- Study notes: useful as a decoding aid while tracing `mb86a16_set_fe()` and DiSEqC helpers, but not a full abstraction layer.
