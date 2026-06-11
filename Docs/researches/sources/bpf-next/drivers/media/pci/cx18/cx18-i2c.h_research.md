# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-i2c.h

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-i2c.h`
- Purpose: declares I2C registration, hardware lookup, and bus init/exit functions.
- Integration role: shared across probe and subdevice setup code.
- Study note: `cx18_find_hw()` is the only lookup helper exposed for V4L2 subdevices grouped by hardware bit.
