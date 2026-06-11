# Research: sources/bpf-next/drivers/pci/controller/pcie-rockchip-host.c

Source group: `group-002952-23ac3cb66154`
Grouped report: `Docs/researches/groups/group-002952-23ac3cb66154_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-rockchip-host.c`
- Purpose: Rockchip AXI PCIe root-complex driver with custom config access for self vs downstream devices, ATU programming for MEM/IO/message space, interrupt handling for subsystem/client/legacy INTx, regulator/power control, and suspend/resume.
- Important symbols/configuration: `rockchip_pcie_host_init_port()` performs reset, port init, Gen1 then optional Gen2 retraining, lane shutdown, vendor/class programming, and optional ASPM capability trimming. Config access is split between `rockchip_pcie_rd/wr_own_conf()` and `_other_conf()`. ATU programming happens through `rockchip_pcie_prog_ob_atu()` and `rockchip_pcie_prog_ib_atu()`.
- Dependencies: Shared Rockchip helper/header layer, regulators, GPIO PERST#, IRQ domains/chained IRQs, host bridge window lists.
- Integration role: Probe parses DT/resources, enables clocks and rails, brings up link, builds INTx domain and ATU mappings, maps a message region, installs IRQs, and hands off to `pci_host_probe()`.
- Risks: `rockchip_pcie_wr_own_conf()` uses unsafe 32-bit RMW for subword writes and explicitly notes possible corruption of adjacent RW1C bits. `rockchip_pcie_cfg_atu()` assumes MEM and IO windows exist and may consume many 1 MiB regions; region budgeting matters. Suspend enters L2 by sending PME_TURN_OFF and can fail if the link does not transition in time.
- Study notes: The resource-window programming path is worth tracing from Linux `bridge->windows` into outbound regions and `msg_bus_addr`; that explains how config, IO, MEM, and message traffic are multiplexed.
