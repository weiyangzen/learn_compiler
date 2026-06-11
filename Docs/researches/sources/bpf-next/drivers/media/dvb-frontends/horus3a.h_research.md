# Research: sources/bpf-next/drivers/media/dvb-frontends/horus3a.h

Source group: `group-002116-f424c0d2916d`
Grouped report: `Docs/researches/groups/group-002116-f424c0d2916d_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/horus3a.h`
Public config/header for Horus3A: it exposes `struct horus3a_config` with I2C address, crystal MHz, and an RF-path callback, plus the attach prototype. Its integration role mirrors HELENE’s satellite side but with a smaller surface. Study note: the doc comment still references `struct helene_config`, which is a minor copy/paste artifact worth treating as documentation noise, not behavior.
