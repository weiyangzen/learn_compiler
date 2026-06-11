# Research: sources/bpf-next/drivers/usb/host/ehci-spear.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-spear.c`
- Purpose/key symbols: ST SPEAr EHCI platform glue with private `struct spear_ehci { struct clk *clk; }`, simple suspend/resume wrappers, a forced 32-bit DMA mask, direct caps-at-offset-0 assumption, and runtime clock enable around `usb_add_hcd()`. Only override is `extra_priv_size`.
- Dependencies/integration/risks: Depends on DT compatible `st,spear600-ehci`, generic platform helpers, and the common EHCI PM hooks. Risk is modest; main assumptions are that register layout starts at 0 and that no additional reset/PHY sequencing is needed.
