# Research: sources/bpf-next/drivers/net/wan/fsl_qmc_hdlc.c

Source group: `group-002717-e87ea6daf982`
Grouped report: `Docs/researches/groups/group-002717-e87ea6daf982_research.md`

## `sources/bpf-next/drivers/net/wan/fsl_qmc_hdlc.c`
- Purpose: HDLC netdevice driver for Freescale QMC channels, optionally backed by a framer device for E1/T1 line status/configuration.
- Important symbols/config: `struct qmc_hdlc_desc`, `struct qmc_hdlc`, framer helpers (`qmc_hdlc_framer_*`), DMA-backed RX/TX queueing, timeslot translation helpers (`qmc_hdlc_xlate_slot_map()` / `qmc_hdlc_xlate_ts_info()`), ioctl handling for TE1 settings, and `qmc_hdlc_attach()` parity/CRC selection.
- Dependencies: generic HDLC core, QMC channel API (`qmc_chan_*`), DMA mapping, framer core, platform/OF, netdevice, and TE1 ioctl structs from the HDLC interface ABI.
- Integration role: converts QMC channel read/write completions into skb RX/TX, maps QMC timeslot masks to Linux `slot_map`, and synchronizes carrier/interface settings with an optional framer referenced by `"fsl,framer"`.
- Risks: `qmc_hdlc_framer_get_iface()` has no `default` for unknown `config.iface`, so future/new framer interface enums would leave `*if_iface` undefined. Descriptor ownership is simple fixed-size rings, so `-EBUSY` from QMC submission directly drives queue backpressure. Carrier updates depend on framer notifier correctness when a framer is present.
- Study notes: probe flow is QMC channel lookup -> mode/timeslot validation -> optional framer get/init -> `alloc_hdlcdev()`/register. Open flow is framer power-on/notifier registration -> `hdlc_open()` -> QMC parameter programming -> RX descriptor priming -> channel start.
