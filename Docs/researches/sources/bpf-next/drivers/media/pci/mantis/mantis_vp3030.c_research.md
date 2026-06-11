# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_vp3030.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp3030.c`
- **Purpose/integration:** Board support for VP-3030 DVB-T using `zl10353` and `tda665x`. It powers/resets differently from the other boards, attaches demod+tuner, and sets `i2c_mode = MANTIS_BYTE_MODE` in `vp3030_config`.
- **Risks/study notes:** VP-3030 is the visible consumer of the bridge’s byte-mode I2C fast path. Its reset/power sequence is custom enough that front-end bring-up issues likely start here rather than in generic DVB code.
