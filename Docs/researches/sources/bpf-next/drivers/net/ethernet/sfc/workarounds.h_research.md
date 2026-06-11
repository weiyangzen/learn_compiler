# Research: sources/bpf-next/drivers/net/ethernet/sfc/workarounds.h

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/workarounds.h`
- Purpose: simple hardware-workaround macros for EF10-family devices.
- Important symbols: `EFX_WORKAROUND_EF10`, `EFX_WORKAROUND_35388`, and `EFX_EF10_WORKAROUND_61265`.
- Dependencies: expects `efx_nic_rev()` and `struct efx_ef10_nic_data` fields in `efx->nic_data`.
- Integration role: compile-time/lightweight policy layer for per-revision behavior elsewhere in the driver.
- Risks: pure macro access; misuse on the wrong NIC type or without correct `nic_data` layout would be unsafe.
- Study notes: only bug IDs and terse comments are present here; the real behavioral effect must be traced at call sites.
