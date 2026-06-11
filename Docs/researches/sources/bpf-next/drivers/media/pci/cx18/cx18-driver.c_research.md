# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-driver.c

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-driver.c`
- Purpose: main PCI driver, module parameter handling, probe/remove lifecycle, first-open firmware sequencing, and high-level card autodetection.
- Important configuration: extensive module params control card/tuner/radio forcing, TV standard override, debug mask, PCI latency policy, and per-stream DMA buffer sizing/counts; `MODULE_PARM_DESC` text documents the user-facing tuning surface.
- Key flows: `cx18_process_options()` validates/derives stream buffer geometry and card choice; `cx18_probe()` performs V4L2 registration, PCI enable/ioremap, power/memory/GPIO/A/V setup, I2C bring-up, EEPROM-based card refinement, IRQ registration, tuner setup, stream registration, and optional submodule request; `cx18_init_on_first_open()` performs double firmware initialization and initial tuner/input/standard programming.
- Dependencies/integration: central glue across PCI, V4L2, firmware, GPIO, I2C, A/V subdev, streams, mailbox API, and tuner helpers; consumes card tables and populates the master `struct cx18`.
- Risks/study notes: initialization order is hardware-sensitive and explicitly redoes memory/SCB setup after EEPROM-driven card changes; first-open firmware path has silicon-workaround duplication and sets failure bits permanently on repeated failure; cleanup path must mirror many partially initialized resources.
