# Research: sources/bpf-next/drivers/net/ethernet/sfc/enum.h

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/enum.h`
- Purpose: common driver enums and bitmask macros for loopback modes and reset types.
- Key symbols: `enum efx_loopback_mode` with internal/wireside grouping macros; `enum reset_type` encoding both reset methods and reset reasons, with `RESET_TYPE_MAX_METHOD` separating scope-ordered methods from later reason-only values.
- Dependencies: pure macro/enum header.
- Integration role: consumed across the driver for PHY loopback control and reset scheduling/reporting.
- Risks: reset enum ordering is semantically significant because `efx_reset()` clears pending bits based on method ordering; comments explicitly note `RESET_TYPE_MCDI_TIMEOUT` violates the hierarchy and must be handled specially.
- Study notes: understanding the reset enum ordering makes the bitmask logic in `efx_schedule_reset()` and `efx_reset()` much clearer.
