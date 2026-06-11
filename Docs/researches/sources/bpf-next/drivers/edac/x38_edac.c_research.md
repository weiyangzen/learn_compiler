# Research: sources/bpf-next/drivers/edac/x38_edac.c

Source group: `group-001283-0c6df3c9a6c0`
Grouped report: `Docs/researches/groups/group-001283-0c6df3c9a6c0_research.md`

## `sources/bpf-next/drivers/edac/x38_edac.c`
- Purpose: Intel X38 memory hub EDAC PCI driver. It maps the MCHBAR MMIO window, discovers DRAM rank boundaries, polls chipset error registers, and reports CE/UE events.
- Important symbols/config: core registers are `X38_ERRSTS`, `X38_C0/C1ECCERRLOG`, `X38_C0/C1DRB`, `X38_TOM`, and `X38_MCHBAR_*`; polling callback is `x38_check()`. `how_many_channel()` inspects `CAPID0` dual-channel disable state; `x38_is_stacked()` and `drb_to_nr_pages()` derive memory layout from DRB/TOM.
- Dependencies/integration: PCI driver using EDAC polling mode (`edac_check`) rather than IRQ/MCE. Uses MMIO mapping through MCHBAR and the EDAC core’s classic csrow/channel model.
- Risks: error capture is explicitly non-atomic; `x38_get_and_clear_error_info()` compensates for CE being overwritten by UE, but races remain inherent. `pvt_info` stores an MMIO pointer directly rather than a typed private struct, which is unusual and brittle.
- Study notes: useful example of older chipset EDAC style: register polling, rank-boundary-based capacity discovery, and sparse error detail with syndrome/rank extraction only.
