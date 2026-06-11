# Research: sources/bpf-next/drivers/media/dvb-frontends/lnbp22.c

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lnbp22.c`
Driver for the LNBP22 LNB supply/control IC, again attaching SEC callbacks to an existing frontend but with a fixed four-byte config payload written to I2C address `0x08`. Main behavior is voltage and “high LNB voltage” control through `config[3]`, with attach-time presence detection via an OFF-state write.

Integration is lightweight and callback-based like the other LNB helpers. Risks/study notes: several config bytes are unexplained magic values, there is no readback/fault monitoring path, and the driver only supports voltage and LLC control, not tone.
