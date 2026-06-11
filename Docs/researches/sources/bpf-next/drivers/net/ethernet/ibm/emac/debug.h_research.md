# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/debug.h

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/debug.h`
Purpose: debug-print macros for EMAC, MAL, ZMII, and RGMII components.

- Important symbols: `DBG`, `DBG2`, `MAL_DBG`, `ZMII_DBG`, `RGMII_DBG`, `EMAC_DBG`, and `NL`.
- Configuration: output is gated by `CONFIG_IBM_EMAC_DEBUG`; `DBG_LEVEL` is either 0 or 1 here, so `DBG2` is effectively disabled unless manually changed.
- Dependencies: includes `core.h`; logs use `%pOF` with `of_node` from device state.
- Integration role: all EMAC-family sources use these macros for trace logging without carrying local `pr_debug` conventions.
- Risks: macro signatures are inconsistent in the disabled branch (`DBG(f,x...)` vs enabled `DBG(d,f,x...)`), but current call sites rely on preprocessing shape used by the enabled/disabled definitions.
- Study notes: the driver mostly uses these as lightweight breadcrumbs around resets, link changes, descriptor flow, and helper-block operations.
