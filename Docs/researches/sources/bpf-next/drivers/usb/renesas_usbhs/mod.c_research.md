# Research: sources/bpf-next/drivers/usb/renesas_usbhs/mod.c

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/mod.c`
- Purpose: role-module switchboard for host/gadget registration plus top-level interrupt dispatch and callback masking.
- Important symbols/config: autonomy helpers (`usbhs_mod_autonomy_mode()`), module registry/current-role selectors (`usbhs_mod_register()`, `usbhs_mod_change()`), `usbhs_mod_probe()`, status helpers, `usbhs_interrupt()`, and `usbhs_irq_callback_update()`.
- Dependencies/integration: mediates between `common.c` and role-specific `mod_host.c` / `mod_gadget.c`; owns the single hardware IRQ and fans it out through function pointers in `struct usbhs_mod`.
- Risks/study notes: interrupt clear sequencing is explicitly “picky” and uses magic masks (`INTSTS0_MAGIC`, `INTSTS1_MAGIC`); wrong callback enable/disable order can lose or retrigger interrupts.
