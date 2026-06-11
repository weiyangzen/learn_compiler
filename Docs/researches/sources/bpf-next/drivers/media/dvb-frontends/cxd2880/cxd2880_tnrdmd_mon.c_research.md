# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_mon.c

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_mon.c`
Common monitor helpers shared across standards. `cxd2880_tnrdmd_mon_rf_lvl` triggers an RF level measurement sequence through both DMD and SYS targets, validates internal CPU status registers, decodes an 11-bit signed value into dB*1000-ish units (`*125` scaling), and optionally applies a board-supplied compensation callback; it also exposes internal CPU status reads. Dependencies are only the common/core headers and I/O abstraction. Risk: RF level measurement is stateful and timing-sensitive, with multiple side-effecting register writes and a hard failure if CPU status bytes are nonzero.
