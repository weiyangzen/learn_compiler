# Research: sources/bpf-next/drivers/net/ethernet/sfc/mcdi.h

Source group: `group-002642-0ac9d5351d29`
Grouped report: `Docs/researches/groups/group-002642-0ac9d5351d29_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi.h`
- Purpose: public MCDI interface definition and protocol buffer accessor layer for the driver.
- Important symbols/config:
  - Request state machine: `enum efx_mcdi_state`.
  - Completion mode selection: `enum efx_mcdi_mode`.
  - Runtime context: `struct efx_mcdi_iface`; wrapper state: `struct efx_mcdi_data`.
  - Optional subsystems: `struct efx_mcdi_mon`, `struct efx_mcdi_mtd_partition`.
  - Accessor/packing macros: `MCDI_DECLARE_BUF`, `MCDI_PTR`, `MCDI_[SET_]WORD/DWORD/QWORD`, array helpers, `MCDI_EVENT_FIELD`, `efx_has_cap`.
- Dependencies:
  - Tied directly to `mcdi_pcol.h` field/offset definitions and `efx_*word` helpers from the NIC codebase.
  - Public APIs here are implemented across `mcdi.c`, `mcdi_filters.c`, and `mcdi_mon.c`.
- Integration role:
  - Serves as the ABI glue layer between generic driver code and generated/manual protocol constants.
  - Encodes alignment rules: 16/32-bit fields aligned, 64-bit fields only 32-bit aligned, with dword-granular buffers.
- Risks:
  - Macro-heavy access patterns are concise but easy to misuse; many assumptions are enforced only with `BUILD_BUG_ON`.
  - Duplicate declarations such as `efx_mcdi_nvram_metadata()` appear in the header; harmless but a maintenance smell.
- Study notes:
  - Understanding the accessor macros is necessary before reading command construction in `mcdi.c` and filter/RSS commands in `mcdi_filters.c`.
  - `efx_has_cap()` shows how capabilities are abstracted through `efx->type->check_caps`.
