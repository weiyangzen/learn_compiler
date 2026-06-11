# Research: sources/bpf-next/drivers/media/pci/pt3/Kconfig

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/pt3/Kconfig`
- Purpose: Kconfig entry for Earthsoft PT3.
- Important symbols/config: `CONFIG_DVB_PT3` depends on `DVB_CORE && PCI && I2C`, selecting `DVB_TC90522`, `MEDIA_TUNER_QM1D1C0042`, and `MEDIA_TUNER_MXL301RF`.
- Dependencies/integration: aligns with PT3’s mixed ISDB-S/ISDB-T frontend topology in `pt3.c`.
- Risks/study notes: no explicit firmware symbol because board-specific init is partly hidden in on-card ROM sequences, not external firmware files.
