# Research: sources/bpf-next/drivers/char/xillybus/xillybus_class.c

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xillybus/xillybus_class.c`
- Purpose: shared helper module that owns the `xillybus` device class and allocates/destroys per-endpoint character-device ranges.
- Important symbols/config: `xillybus_init_chrdev()`, `xillybus_cleanup_chrdev()`, `xillybus_find_inode()`; internal `xilly_unit` tracks major/minor range, cdev, name, and private pointer.
- Dependencies/integration: used by both the PCIe/OF core and the USB driver to turn IDT-provided channel names into device nodes.
- Risks/study notes: IDT name parsing is strict and treats CRC-valid-but-length-wrong tables as fatal; enumeration logic avoids class-name collisions by suffixing `_NN`.
