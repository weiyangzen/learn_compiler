# Research: sources/bpf-next/arch/mips/alchemy/common/platform.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/alchemy/common/platform.c`
Purpose: registers core on-SoC platform devices for Alchemy CPUs: UARTs, USB host controllers, and Ethernet MACs.

Important symbols/configuration: `PORT()` macro builds `plat_serial8250_port` entries; `au1x00_uart_data` is indexed by CPU type; `alchemy_setup_uarts()` allocates per-CPU port tables and fills `uartclk`; `alchemy_setup_usb()` instantiates `ohci-platform`/`ehci-platform`; MAC resources come from `MAC_RES()` tables and `au1xxx_override_eth_cfg()` lets board code override ETH platdata.

Dependencies: Linux platform bus, clock framework, 8250 serial core, EHCI/OHCI platform pdata, PROM helper `prom_get_ethernet_addr()`, Alchemy USB power shim `alchemy_usb_control()`, and machine helpers like `alchemy_get_uarts()`/`alchemy_get_macs()`.

Integration role: `au1xxx_platform_init()` is `arch_initcall`, so common SoC devices appear before later board-specific device setup; board code can still override Ethernet config before registration.

Risks: `au1xx0_uart_device` and ETH platform devices are static singletons whose `platform_data`/`resource` pointers are mutated at init time; cleanup on partial failure is minimal; MAC1 enablement depends on `SYS_PF_NI2` pinmux state.

Study notes: this is shared SoC-level registration, not devboard-specific glue; read it together with `common/usb.c` and devboard files that add extra external peripherals.
