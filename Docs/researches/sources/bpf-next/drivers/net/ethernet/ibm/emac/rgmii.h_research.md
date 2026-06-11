# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/rgmii.h

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/rgmii.h`
Purpose: public declarations for the RGMII bridge helper.

- Important symbols: `struct rgmii_regs`, `struct rgmii_instance`, `EMAC_RGMII_FLAG_HAS_MDIO`, and the attach/speed/MDIO/register-dump APIs.
- Configuration: all APIs compile to stubs when `CONFIG_IBM_EMAC_RGMII` is disabled.
- Dependencies: consumed by `core.h`/`core.c` and implemented in `rgmii.c`.
- Integration role: provides a clean optional dependency layer so EMAC core can compile regardless of RGMII support.
- Risks: stubbed-out build mode returns `-ENXIO` on attach, so feature-bit setup in `core.c` must stay consistent with Kconfig or probe will fail.
- Study notes: this header is mostly interface and stub logic; the real behavioral detail is in `rgmii.c`.
