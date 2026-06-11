# Research: sources/bpf-next/drivers/media/pci/zoran/zoran_device.h

Source group: `group-002177-e2e5f35a6eac`
Grouped report: `Docs/researches/groups/group-002177-e2e5f35a6eac_research.md`

## `sources/bpf-next/drivers/media/pci/zoran/zoran_device.h`
- Purpose: declarations for low-level controller/JPEG/I2C-helper APIs and convenience macros for subdevice calls.
- Important symbols/config: exports GPIO, post-office accessors, JPEG control, raw capture toggles, IRQ entrypoint, PCI master helpers, hardware init/reset, and `decoder_call` / `encoder_call` wrappers.
- Dependencies/integration: shared by the probe layer, ioctl/queue layer, and codec-specific code.
- Risks: a number of declared functions depend on hidden sequencing and lock assumptions rather than typed contracts.
- Study notes: useful as the quick index to where hardware-manipulating logic lives.
