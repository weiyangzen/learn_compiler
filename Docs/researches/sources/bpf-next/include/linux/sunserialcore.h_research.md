# Research: sources/bpf-next/include/linux/sunserialcore.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunserialcore.h`
Purpose: shared SUN serial/keyboard/mouse support layer on top of the generic UART/console infrastructure. Important symbols/config: keyboard constants (`SUNKBD_*`), mouse baud helpers, minor registration helpers, and console matching/termios setup functions. Dependencies/integration: plugs into device tree, `serial_core`, and console registration. Risks/study notes: mostly interface declarations; console matching depends on coherent device-node and UART numbering information supplied by the calling driver.
