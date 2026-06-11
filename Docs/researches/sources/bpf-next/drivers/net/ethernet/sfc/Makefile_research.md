# Research: sources/bpf-next/drivers/net/ethernet/sfc/Makefile

Source group: `group-002635-538f91e4b750`
Grouped report: `Docs/researches/groups/group-002635-538f91e4b750_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/Makefile`
Purpose: object composition for the SFC driver family.

- Important symbols/config: core `sfc-y` object list, optional `sfc-$(CONFIG_SFC_MTD)` and `sfc-$(CONFIG_SFC_SRIOV)` additions, plus subdirectory objects for `falcon/` and `siena/`.
- Dependencies: Kconfig symbols from `drivers/net/ethernet/sfc`.
- Integration role: declares that `sfc.o` is a composite driver spanning common code, EF10/EF100 backends, devlink/reflash support, and optional SR-IOV/MAE/TC plumbing.
- Risks/study notes: this Makefile shows the stack split clearly: EF100 support is not a separate module, it is part of `sfc.o`.
