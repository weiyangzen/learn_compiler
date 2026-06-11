# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_chip_type.h

Source group: `group-002436-3410837b6fdc`
Grouped report: `Docs/researches/groups/group-002436-3410837b6fdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_chip_type.h`
- Purpose: central chip-version/revision encoding helpers for T4/T5/T6.
- Important symbols/configuration: `CHELSIO_CHIP_CODE(version, revision)`, `CHELSIO_CHIP_VERSION(code)`, `CHELSIO_CHIP_RELEASE(code)`, `CHELSIO_PCI_ID_VER(__DeviceID)`; enum values `T4_A1`, `T4_A2`, `T5_A0`, `T5_A1`, `T6_A0`; convenience predicates `is_t4()`, `is_t5()`, `is_t6()`.
- Dependencies/integration: heavily used as the branch point for protocol/layout differences, especially in `sge.c` and `smt.c` where descriptor formats, doorbells, buffer semantics, and firmware commands change by generation.
- Risks: only T4/T5/T6 are represented; callers often compare `CHELSIO_CHIP_VERSION(chip) <= CHELSIO_T5`, so future chip additions would need careful audit.
- Study notes: distinguish PCI device-ID version extraction from internal encoded chip codes; many driver paths key off version only, not specific revision, so revision enums matter mainly for errata-specific code elsewhere.
