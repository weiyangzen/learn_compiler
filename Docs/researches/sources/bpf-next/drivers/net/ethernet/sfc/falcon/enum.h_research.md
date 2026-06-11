# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/enum.h

Source group: `group-002638-db78b025c8aa`
Grouped report: `Docs/researches/groups/group-002638-db78b025c8aa_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/enum.h`
Purpose: shared enumerations and helper macros for Falcon loopback modes and reset types.

Important symbols/configuration:
- `enum ef4_loopback_mode`: enumerates internal, external, and wireside loopbacks; `LOOPBACK_TEST_MAX` caps the tested subset at `LOOPBACK_PMAPMD`.
- Loopback classification macros:
  - `LOOPBACKS_INTERNAL`, `LOOPBACKS_WS`, `LOOPBACKS_EXTERNAL(_efx)`,
  - `LOOPBACK_MASK`, `LOOPBACK_INTERNAL`, `LOOPBACK_EXTERNAL`,
  - `LOOPBACK_CHANGED`, `LOOPBACK_OUT_OF`.
- `enum reset_type`: distinguishes reset methods/scopes from reset reasons; `RESET_TYPE_MAX_METHOD` divides the two categories.

Dependencies:
- Used throughout the driver for self-tests, link handling, reset scheduling, and user-visible naming.
- String tables in `efx.c` must stay aligned with these enums.

Integration role:
- Provides the symbolic state vocabulary used by ethtool self-tests and reset orchestration.
- The macros let control code ask semantic questions about loopback mode classes without open-coding bit logic.

Risks:
- The comment explicitly warns to keep related defines synchronized with the enum; drift between enum values, string tables, and masks would misreport modes or mis-handle reset scope.
- Reset ordering is semantic, not just numeric; `ef4_schedule_reset()` and bit-clearing logic rely on that ordering.

Study notes:
- Read this before the reset and self-test code; much of their branching becomes clearer once the enum semantics are known.
- The reset enum is particularly important because “reason” values are later mapped to “method” values.
