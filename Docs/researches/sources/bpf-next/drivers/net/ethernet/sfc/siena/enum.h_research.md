# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/enum.h

Source group: `group-002644-fde9f5f5b6d7`
Grouped report: `Docs/researches/groups/group-002644-fde9f5f5b6d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/enum.h`
- Purpose: enumerates loopback modes and reset types, plus helper masks/macros around them.
- Important symbols: `enum efx_loopback_mode`, `LOOPBACK_TEST_MAX`, `LOOPBACKS_INTERNAL`, `LOOPBACKS_WS`, `LOOPBACK_*` macros; `enum reset_type` with method/reason split and `RESET_TYPE_MAX_METHOD`.
- Dependencies: used by self-test selection/reporting, port reconfiguration logic, and reset scheduling.
- Integration role: establishes shared symbolic values that feed bitmask checks, array sizing, and string tables in other files.
- Risks: comments note required synchronization with related defines; reset enum ordering is semantically important because reset scopes are cleared with bit arithmetic.
- Study notes: `RESET_TYPE_MCDI_TIMEOUT` is intentionally outside the normal scope hierarchy; that exception explains several special-case branches in reset code.
