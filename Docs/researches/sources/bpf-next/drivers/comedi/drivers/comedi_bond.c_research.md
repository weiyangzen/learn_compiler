# Research: sources/bpf-next/drivers/comedi/drivers/comedi_bond.c

Source group: `group-001203-fc8c8c9a8d5e`
Grouped report: `Docs/researches/groups/group-001203-fc8c8c9a8d5e_research.md`

## `sources/bpf-next/drivers/comedi/drivers/comedi_bond.c`
- Purpose: synthetic driver that bonds multiple existing Comedi DIO subdevices from multiple minors into one larger virtual DIO subdevice.
- Important symbols/configuration: `bonded_device` captures opened device/minor/subdevice/channel count; `comedi_bond_private` owns the dynamic array and total channel count. Device selection comes from manual attach config options listing minors.
- Dependencies: Comedi userspace-facing open/close/query helpers from `comedilib`/`comedidev`, dynamic memory, bitmap utilities.
- Integration role: not hardware-facing; it is an aggregation layer. `do_dev_config()` opens each listed `/dev/comediN`, finds all `COMEDI_SUBD_DIO` subdevices, appends them in order, and `bonding_dio_insn_bits()`/`bonding_dio_insn_config()` translate bonded channel ranges back into underlying device operations.
- Risks: DIO-only, no command support, and manual attach only. Error handling during partial bonding is complex because it opens external devices and reallocates the device list incrementally. The `data[1]` packing logic only supports up to 32 channels per bitfield transaction from a given base channel.
- Study notes: the interesting part is channel remapping across heterogeneous subdevices. Read `bonding_dio_insn_bits()` for the range-splitting logic and `bonding_detach()` for minor deduplication during close.
