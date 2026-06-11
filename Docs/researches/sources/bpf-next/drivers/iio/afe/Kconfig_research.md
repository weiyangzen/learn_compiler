# Research: sources/bpf-next/drivers/iio/afe/Kconfig

Source group: `group-001938-ae628ffcd70a`
Grouped report: `Docs/researches/groups/group-001938-ae628ffcd70a_research.md`

## `sources/bpf-next/drivers/iio/afe/Kconfig`
- Purpose: Kconfig menu for analog front-end helper drivers.
- Important symbols/config: single `IIO_RESCALE` tristate.
- Dependencies: none beyond IIO core.
- Integration role: exposes a generic rescaler pseudo-device that wraps another IIO channel.
- Risks: none in this file.
- Study notes: the menu is intentionally small; all interesting behavior is in `iio-rescale.c`.
