# Research: sources/bpf-next/drivers/phy/allwinner/Makefile

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/phy/allwinner/Makefile`
- Purpose: kbuild list for Allwinner PHY objects.
- Important symbols/config: each config symbol maps one-to-one to its implementation object: `phy-sun4i-usb.o`, `phy-sun6i-mipi-dphy.o`, `phy-sun9i-usb.o`, `phy-sun50i-usb3.o`.
- Integration role: leaf build manifest for the Allwinner subtree included from the root PHY Makefile.
- Dependencies: no runtime logic; mirrors `allwinner/Kconfig`.
- Risks/study notes: straightforward; useful as the authoritative source for object filenames when cross-referencing config symbols to code.
