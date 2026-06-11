# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbt_precomp.h

Source group: `group-002858-7d9cb47c08cc`
Grouped report: `Docs/researches/groups/group-002858-7d9cb47c08cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbt_precomp.h`
- Purpose: umbrella precompiled-style header for `rtlwifi` Bluetooth coexistence code.
- Important symbols/configuration: pulls in core rtlwifi headers plus `halbtcoutsrc.h` and chip-specific coexistence headers; defines interface constants `RT_PCI_INTERFACE`, `RT_USB_INTERFACE`, `RT_SDIO_INTERFACE`, and hard-wires `DEV_BUS_TYPE` to `RT_PCI_INTERFACE`.
- Dependencies: depends on the broader `rtlwifi` internal headers (`wifi.h`, `efuse.h`, `base.h`, `regd.h`, `cam.h`, `ps.h`, `pci.h`) and the coexistence headers in the same subtree.
- Integration role: centralizes include ordering and common macros for coexistence sources compiled by `btcoexist/Makefile`.
- Risks: the hard-coded `DEV_BUS_TYPE RT_PCI_INTERFACE` suggests this coexistence stack is PCI-oriented despite generic interface constants; it also locally redefines `BIT0`..`BIT31` instead of using standard kernel bit macros, which can encourage duplication.
- Study notes: treat this as an include hub rather than logic; the real behavior lives in `halbtcoutsrc` and the per-chip coexistence sources.
