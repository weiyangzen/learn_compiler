# Research: sources/bpf-next/drivers/media/usb/dvb-usb/dvb-usb-common.h

Source group: `group-002251-254c38939361`
Grouped report: `Docs/researches/groups/group-002251-254c38939361_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/dvb-usb-common.h`
- Purpose: internal header for the generic DVB-USB library.
- Important symbols: global debug flags, debug print macros, prototypes for firmware download, power control, URB lifecycle, adapter stream/DVB/frontend init-exit, I2C init-exit, and remote init-exit.
- Dependencies: includes public `dvb-usb.h`; consumed by the library `.c` files in this subset.
- Integration role: central private interface tying together `dvb-usb-init`, `-dvb`, `-i2c`, `-firmware`, `-remote`, and `-urb`.
- Risks: purely internal; drift between declarations and implementations would break the library build.
- Study notes: use this as the roadmap for the generic library’s subsystem split.
