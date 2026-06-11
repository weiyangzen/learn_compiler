# Research: sources/bpf-next/drivers/media/pci/cobalt/cobalt-driver.c

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-driver.c`
- Purpose: top-level PCI probe/remove and subsystem orchestration for Cobalt.
- Important symbols: `cobalt_setup_pci()` enables device, validates PCIe lane width, maps BARs, disables interrupts, allocates MSI, requests IRQ, initializes DMA; `cobalt_stream_struct_init()` maps logical streams to DMA/video channels; `cobalt_subdevs_init()` and `_hsma_init()` instantiate ADV7604/ADV7842/ADV7511 subdevices and EDID; `cobalt_probe()` sequences full initialization; `cobalt_remove()` tears it down.
- Dependencies: PCI, V4L2 subdev framework, custom I2C buses, Omnitek DMA, flash, ALSA, ADV76xx/7511 chips.
- Integration role: central composition root; all Cobalt submodules hang off the `struct cobalt` created here.
- Risks: several init steps return early after partial hardware programming; `cobalt_subdevs_hsma_init()` has fallback RX/TX probe behavior that depends on reset/power bits and can be subtle; PCIe lane-width check fails probe if seating looks wrong.
- Study notes: read `cobalt_probe()` as the architecture outline; `edid[]` is baked into the driver and pushed into HDMI receivers.
