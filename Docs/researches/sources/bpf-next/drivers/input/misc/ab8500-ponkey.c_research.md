# Research: sources/bpf-next/drivers/input/misc/ab8500-ponkey.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/misc/ab8500-ponkey.c`
AB8500 power-on key driver that translates two named IRQs into `KEY_POWER` press/release transitions. Probe resolves `ONKEY_DBF` and `ONKEY_DBR`, allocates an input device, requests both IRQs, and the handler reports `true` for falling and `false` for rising. Integration is as a platform child of the AB8500 MFD with OF compatible `stericsson,ab8500-ponkey`; the key implementation detail is that state comes from IRQ identity, not a status register read.
