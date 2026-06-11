# Research: sources/bpf-next/drivers/comedi/drivers/amplc_dio200.h

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/amplc_dio200.h`
- Shared internal header for ISA and PCI(e) DIO200 drivers. It defines the subdevice-type enum (`sd_intr`, `sd_8255`, `sd_8254`, `sd_timer`), board metadata (`mainbar`, `sdtype[]`, `sdinfo[]`, feature flags), and public helper entry points `amplc_dio200_common_attach()` and `amplc_dio200_set_enhance()`.
- Integration role is structural: both ISA and PCI(e) front-ends depend on this exact layout to describe board topology to the common implementation. Risk/study note: because `sdinfo[]` is overloaded by subdevice type, consumers must interpret it consistently or subdevice construction breaks silently.
