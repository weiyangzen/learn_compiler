# Research: sources/bpf-next/drivers/soc/pxa/ssp.c

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/pxa/ssp.c`
- Purpose: generic PXA SSP port discovery/ownership layer, exposing request/free APIs used by client drivers.
- Important symbols: global `ssp_list`, exported APIs `pxa_ssp_request()`, `pxa_ssp_request_of()`, `pxa_ssp_free()`, and platform driver `pxa_ssp_driver`.
- Dependencies/integration: uses platform resources, clocks, optional OF matching for SSP type selection, and stores discovered ports in a global list rather than exposing a bus.
- Risks: lifetime is cooperative; clients keep raw `struct ssp_device *` pointers and remove just deletes from the list. OF-probed devices use `of_node` matching, while non-OF devices get numeric `port_id`; callers must use the matching request API.
- Study notes: probe mostly maps resources and records metadata. It does not enable hardware or program registers; this is an ownership/lookup layer for higher-level SSP users.
