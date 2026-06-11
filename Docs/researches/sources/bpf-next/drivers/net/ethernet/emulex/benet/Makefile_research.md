# Research: sources/bpf-next/drivers/net/ethernet/emulex/benet/Makefile

Source group: `group-002445-99b2d084d476`
Grouped report: `Docs/researches/groups/group-002445-99b2d084d476_research.md`

## `sources/bpf-next/drivers/net/ethernet/emulex/benet/Makefile`
- Purpose: build composition for the `be2net` driver.
- Important symbols/config:
  - `obj-$(CONFIG_BE2NET) += be2net.o`
  - `be2net-y := be_main.o be_cmds.o be_ethtool.o be_roce.o`
- Dependencies: kbuild; source files listed are not included in the prompt.
- Integration role: links the benet driver from four translation units, indicating a split across main datapath, firmware/command handling, ethtool, and RoCE support.
- Risks: none visible here; the main note is that `be.h` is shared across multiple C files.
- Study notes: `be_roce.o` being unconditional inside `be2net-y` suggests runtime/compile-time feature guards are handled inside the sources rather than Makefile selection.
