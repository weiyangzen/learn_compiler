# Research: sources/bpf-next/drivers/dma/idxd/init.c

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/idxd/init.c`
Top-level PCI probe/remove/init module for IDXD/DSA/IAA hardware. It defines driver data per accelerator type, gates module load on CPU features (`MOVDIR64B`, optionally `ENQCMD`), sets up device objects/capabilities/interrupts/internal arrays, enables SVA/system PASID when possible, registers subdrivers/cdev/debugfs, and contains FLR save/restore logic via `idxd_saved_states`. Integration role is orchestration: it ties together the custom bus, core control path, DMAEngine binding, user cdev path, debugfs, perfmon, and PCI error handling. Risks are concentrated in lifecycle complexity: partial probe unwinds span PCI, PASID, EVL, workqueues, sysfs devices, and interrupts; FLR restore only explicitly rebinds user WQs in the visible code; and state copying/restoration duplicates large in-memory objects with selective field restoration.
