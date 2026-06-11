# Research: sources/bpf-next/drivers/most/Makefile

Source group: `group-002328-ca76f3eb83f1`
Grouped report: `Docs/researches/groups/group-002328-ca76f3eb83f1_research.md`

## `sources/bpf-next/drivers/most/Makefile`
- Purpose: build wiring for the MOST stack.
- Important configuration: `most_core` is built from `core.o` and `configfs.o`. Optional modules `most_usb.o`, `most_cdev.o`, and `most_snd.o` are selected by `CONFIG_MOST_USB_HDM`, `CONFIG_MOST_CDEV`, and `CONFIG_MOST_SND`.
- Integration role: this is the mechanical bridge between Kconfig symbols and the final module/object composition.
- Study notes: because `configfs.o` is linked into `most_core.o`, configfs support is not a separate module in this subset; it is part of the core.
