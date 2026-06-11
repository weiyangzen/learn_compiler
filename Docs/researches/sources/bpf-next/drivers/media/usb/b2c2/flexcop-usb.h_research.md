# Research: sources/bpf-next/drivers/media/usb/b2c2/flexcop-usb.h

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/b2c2/flexcop-usb.h`
- Purpose: FlexCop USB-private definitions.
- Important symbols: transfer sizing constants (`B2C2_USB_FRAMES_PER_ISO`, `B2C2_USB_NUM_ISO_URB`), pipe macros, `struct flexcop_usb`, USB request enums, I2C function enums, utility enums, and V8 memory constants.
- Dependencies/integration: consumed by `flexcop-usb.c` and layered over common FlexCop core types.
- Risks/study notes: `struct flexcop_usb.data[80]` caps USB control-message payload sizes; callers explicitly check against it.
