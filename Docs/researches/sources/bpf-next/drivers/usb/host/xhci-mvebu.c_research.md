# Research: sources/bpf-next/drivers/usb/host/xhci-mvebu.c

Source group: `group-003439-829b55960094`
Grouped report: `Docs/researches/groups/group-003439-829b55960094_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-mvebu.c`
- Purpose: Marvell EBU-specific quirk code that programs xHCI DRAM/MBus windows before normal controller use.
- Important symbols/config: `USB3_MAX_WINDOWS`, `USB3_WIN_CTRL/BASE`, `xhci_mvebu_mbus_config()`, and public quirk entry `xhci_mvebu_mbus_init_quirk()`.
- Dependencies: Marvell MBus API (`mv_mbus_dram_info()` and DRAM target descriptors), platform resource lookup, and raw `ioremap/iounmap`.
- Integration role: called from platform glue as an init quirk to ensure the controller can access system DRAM through properly configured address decode windows.
- Risks: programs at most 4 windows and assumes `dram->num_cs` fits; uses non-devm mapping intentionally for probe-time-only programming, so callers must ensure this runs only during setup.
- Study notes: the function clears all windows first, then maps each DRAM chip select 1:1 into an xHCI window using size, base, attributes, and MBus target ID.
