# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/zmii.h

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/zmii.h`
Purpose: public declarations for the ZMII bridge helper.

- Important symbols: `struct zmii_regs`, `struct zmii_instance`, and the attach/speed/MDIO/register-dump APIs.
- Configuration: all entry points stub out when `CONFIG_IBM_EMAC_ZMII` is disabled.
- Dependencies: consumed by `core.h`/`core.c` and implemented in `zmii.c`.
- Integration role: optional abstraction for a shared PHY bridge block without forcing unconditional linkage from the EMAC core.
- Risks: `mode` is stored once per bridge, so multi-user disagreement is rejected at attach time.
- Study notes: the saved firmware `FER` value is exposed only here and in `zmii.c`; that is the basis of the legacy autodetect path.
