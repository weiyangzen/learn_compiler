# Research: sources/bpf-next/drivers/misc/mei/gsc-me.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mei/gsc-me.c`
- Purpose: auxiliary transport driver for Intel Graphics System Controller MEI endpoints embedded in graphics devices.
- Important symbols/config: probe/remove and PM handlers; `mei_gsc_read_hfs()` for status register access; `mei_gsc_set_ext_op_mem()` for external operational memory setup; ID table covers `i915.mei-gsc`, `i915.mei-gscfi`, `xe.mei-gscfi`.
- Dependencies: auxiliary bus, MEI ME transport core (`mei_me_dev_init`, `mei_register`, `mei_start/restart/stop`), IRQ or polling mode, runtime PM, optional external-op-memory resource from the auxiliary parent.
- Integration role: instantiates a full `mei_device` on top of a graphics-provided auxiliary device, enabling the generic MEI bus/client ecosystem for GSC firmware.
- Risks: probe intentionally tolerates firmware handshake failure after registration, so a device may exist mainly for status exposure; PM runtime suspend only succeeds when writes are idle.
- Study notes: when `ext_op_mem` exists, probe/resume reprograms hardware and sets `dev->pxp_mode = MEI_DEV_PXP_INIT`, which later influences MKHI/GFX-memory-ready fixups in `bus-fixup.c`.
