# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/Makefile

Source group: `group-002438-87dee1e001f4`
Grouped report: `Docs/researches/groups/group-002438-87dee1e001f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/Makefile`

Purpose: Kbuild manifest for the VF driver.

Important symbols/configuration:
- `obj-$(CONFIG_CHELSIO_T4VF) += cxgb4vf.o`: driver is built only when the config option is enabled.
- `cxgb4vf-objs := cxgb4vf_main.o t4vf_hw.o sge.o`: final module is composed of PCI/netdev logic, VF hardware/firmware glue, and SGE queue handling.

Dependencies:
- Linux Kbuild.
- Assumes `t4vf_hw.c` and `sge.c` provide the lower-level helpers referenced from `cxgb4vf_main.c`.

Integration role:
- Defines the compilation unit split for the SR-IOV VF driver.

Risks:
- Very small surface here; primary risk is object list drift if symbols move between files without updating Kbuild.

Study notes:
- Useful map of subsystem boundaries: main control path vs hardware/mailbox vs queue engine.
