# Research: sources/bpf-next/drivers/net/ethernet/intel/e1000/Makefile

Source group: `group-002476-c81c8bd7da7f`
Grouped report: `Docs/researches/groups/group-002476-c81c8bd7da7f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/e1000/Makefile`
- Purpose: Kbuild fragment for the Intel PRO/1000 driver.
- Important symbols/configuration: `obj-$(CONFIG_E1000) += e1000.o` gates build on `CONFIG_E1000`; `e1000-y := e1000_main.o e1000_hw.o e1000_ethtool.o e1000_param.o` defines the composite object list.
- Dependencies: Linux Kbuild’s multi-object module convention; assumes those four translation units exist and link into `e1000.o`.
- Integration role: this is the build-time manifest for the driver, showing that ethtool support is split into `e1000_ethtool.o` and that hardware logic lives in `e1000_hw.o`.
- Risks: none in logic, but it is ABI-relevant for build composition because file ordering and inclusion determine what ships in the driver object.
- Study notes: use this file as the entry point for understanding code layout; it identifies the minimal source set for the e1000 driver.
