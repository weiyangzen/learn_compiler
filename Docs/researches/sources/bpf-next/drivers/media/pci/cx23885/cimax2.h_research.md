# Research: sources/bpf-next/drivers/media/pci/cx23885/cimax2.h

Source group: `group-002159-5a9141f4f708`
Grouped report: `Docs/researches/groups/group-002159-5a9141f4f708_research.md`

## `sources/bpf-next/drivers/media/pci/cx23885/cimax2.h`
- Purpose: exports the NetUP CIMax2 CI API used by cx23885 board/port code.
- Important symbols: declarations for CAM read/write ops, slot control/status, `netup_ci_init()`, and `netup_ci_exit()`.
- Dependencies: `dvb_ca_en50221` and cx23885 device/port types.
- Integration role: driver-internal public surface for the CIMax2-backed CI path.
- Risks: none beyond dependence on matching `cimax2.c` semantics.
- Study notes: unlike `altera-ci.h`, there are no Kconfig stubs here because `cimax2.o` is built into the main module.
