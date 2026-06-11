# Research: sources/bpf-next/tools/iio/lsiio.c

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/iio/lsiio.c`
- Discovery tool that lists IIO devices and triggers, with optional per-device channel dumping at higher verbosity. It scans `iio_dir`, reads each device/trigger `name`, and formats a simple inventory view.
- Important symbols: `verblevel`, `dump_one_device()`, `dump_one_trigger()`, `dump_channels()`, and local `check_prefix()/check_postfix()`. It depends on the `iio_utils` read helpers and sysfs directory layout.
- Study note: this is the least stateful IIO tool and a good orientation entry point before reading the buffer/event tools.
