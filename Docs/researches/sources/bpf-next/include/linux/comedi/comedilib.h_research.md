# Research: sources/bpf-next/include/linux/comedi/comedilib.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/comedi/comedilib.h`
Purpose: thin in-kernel COMEDI client API for opening/closing a COMEDI device and performing basic digital I/O queries/configuration.

- Important symbols: `comedi_open_from()`, `comedi_close_from()` are the real entry points; `comedi_open()`/`comedi_close()` are inline wrappers hardcoding `from = -1`. DIO helpers include `comedi_dio_get_config()`, `comedi_dio_config()`, `comedi_dio_bitfield2()`, plus subdevice/channel discovery helpers.
- Dependencies: depends on `struct comedi_device` being defined elsewhere; this header only exposes function signatures.
- Integration role: consumer-facing header for other kernel code that wants to talk to COMEDI devices without reaching into lower-level driver internals.
- Risks: string path parsing is delegated to `comedi_open_from()`; callers depend on the fake `/dev/comediN` naming convention. Lifetime and locking rules are not described here.
- Study notes: this is intentionally narrow; actual behavior, error codes, and permission/lifetime semantics live in implementation files not shown.
