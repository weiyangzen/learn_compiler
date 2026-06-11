# Research: sources/bpf-next/drivers/media/pci/saa7134/saa7134-core.c

Source group: `group-002172-c2650d4de884`
Grouped report: `Docs/researches/groups/group-002172-c2650d4de884_research.md`

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-core.c`
- Purpose: main PCI/V4L2 driver core for SAA7130/34 boards; owns probe/remove, MMIO/IRQ setup, DMA queue lifecycles, suspend/resume, and submodule attachment.
- Important symbols/config: module params for debug, ALSA enable, latency, `saa7134_userptr`, per-device node numbers, `saa7134_devlist`/`mops_list`, exported DMA sound hooks, async `request_submodules()`, DMA pagetable helpers, and `saa7134_set_dmabits()` which maps active capture paths onto chip DMA/task/IRQ bits.
- Dependencies: PCI, DMA API, V4L2/vb2, media controller, workqueues/timers, board tables and many sibling units (`video`, `vbi`, `ts`, `input`, `tvaudio`, `i2c`); MPEG backends plug in through `struct saa7134_mpeg_ops`.
- Integration role: `saa7134_initdev()` creates the device, initializes hardware in two phases, registers I2C/subdevs/video nodes, optionally media entities, then attaches matching MPEG backend from `mops_list`; IRQ handler fans out to video/VBI/TS/IR paths and preserves RA3 interrupts for the ALSA sidecar.
- Risks: probe/remove error paths are complex; `saa7134_pgtable_build()` and buffer/page helpers trust callers not to exceed the 4 MB DMA address space; async module loading means media topology can change after registration; resume explicitly disables DMA audio with a `FIXME`.
- Study notes: follow `probe -> hwinit1 -> i2c_register -> hwinit2 -> video register`, then `irq -> *_done -> saa7134_buffer_finish/next`; `need_two` queues and field-split setup are the key abstractions for DMA scheduling.
