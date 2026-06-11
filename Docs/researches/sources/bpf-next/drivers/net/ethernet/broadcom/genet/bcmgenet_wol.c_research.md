# Research: sources/bpf-next/drivers/net/ethernet/broadcom/genet/bcmgenet_wol.c

Source group: `group-002418-06c08590ed7e`
Grouped report: `Docs/researches/groups/group-002418-06c08590ed7e_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/genet/bcmgenet_wol.c`
- Purpose: GENET Wake-on-LAN support, layered on top of the main driver and optionally the PHY’s own WoL support.
- Important symbols/configuration: `bcmgenet_get_wol()` merges PHY-advertised WoL with MAC capabilities; `bcmgenet_set_wol()` manages `priv->wolopts`, secure-on password storage, and IRQ wake bookkeeping; `bcmgenet_wol_power_down_cfg()` programs MPD, secure password registers, ACPI/HFB wake logic, enables the WoL clock, forces RX/CRC-forward state, and masks in wake interrupts; `bcmgenet_wol_power_up_cfg()` unwinds that state.
- Dependencies: libphy ethtool WoL helpers, device wakeup APIs, GENET register definitions from `bcmgenet.h`, and `priv->phydev` state/locking.
- Integration role: called from the main driver’s ethtool ops and suspend/resume power-mode transitions (`GENET_POWER_WOL_MAGIC`). It is the MAC-side half of WoL while still deferring to PHY WoL when possible.
- Risks: assumes `dev->phydev` exists in the power transition paths that touch PHY state; wake IRQ enable/disable balance depends on `priv->wol_irq_disabled`; recovery from partially programmed WoL mode is handled, but only for the explicit failure cases shown.
- Study notes: compare `bcmgenet_set_wol()` with `bcmgenet_suspend_noirq()`/`resume_noirq()` in `bcmgenet.c` to see how user-visible WoL policy becomes low-power hardware programming.
