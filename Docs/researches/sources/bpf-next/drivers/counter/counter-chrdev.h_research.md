# Research: sources/bpf-next/drivers/counter/counter-chrdev.h

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/counter/counter-chrdev.h`
Tiny internal header exposing `counter_chrdev_add()` and `counter_chrdev_remove()` to the core. Dependency is only `<linux/counter.h>`. Integration role: lets `counter-core.c` initialize/free the event FIFO and cdev support. Risk is minimal; it is purely an internal declaration boundary.
