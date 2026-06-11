# Research: sources/bpf-next/drivers/media/pci/bt8xx/bttv.h

Source group: `group-002156-b921ea705144`
Grouped report: `Docs/researches/groups/group-002156-b921ea705144_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv.h`
- Purpose: public bttv interface/header for other modules: board IDs, card table shape, legacy and new GPIO APIs, I2C helper declarations, and sub-bus types.
- Important symbols/config: long list of `BTTV_BOARD_*` identifiers; `struct bttv_core`; `struct tvcard`; `MUXSEL(...)` macro family for compile-time mux packing; subdevice and GPIO API declarations.
- Dependencies: V4L2, I2C, tuner, Linux device model.
- Integration role: stable-ish ABI surface for sibling drivers and external consumers. It exposes enough to identify cards, register subdrivers, and perform GPIO/I2C-adjacent operations without including the private `bttvp.h`.
- Risks: the board ID list is effectively ABI and sprawling; mistakes in `MUXSEL` use are compile-time silent bit packing errors. Some interfaces are explicitly obsolete but still exported.
- Study notes: `struct tvcard` explains most board-specific hooks used by `bttv-driver.c`; `bttv_core` is the shared object passed into subdevices.
