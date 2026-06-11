# Research: sources/bpf-next/drivers/net/ethernet/smsc/smc91x.c

Source group: `group-002650-e30173178b91`
Grouped report: `Docs/researches/groups/group-002650-e30173178b91_research.md`

## `sources/bpf-next/drivers/net/ethernet/smsc/smc91x.c`
- **Purpose:** Unified platform driver for SMSC 91C9x/91C1xx devices using the chip’s internal MMU/FIFO model rather than descriptor DMA, with PHY management, EEPROM access, ethtool, DT/ACPI matching, and suspend/resume support.
- **Important symbols/config:** module params `nowait` and `watchdog`; `CARDNAME`, `MAX_IRQ_LOOPS`, `THROTTLE_TX_PKTS`; core routines `smc_reset`, `smc_enable`, `smc_shutdown`, `smc_rcv`, `smc_hard_start_xmit`, `smc_interrupt`, `smc_phy_configure`; netdev ops `smc_netdev_ops`; ethtool EEPROM handlers.
- **Dependencies:** Heavy dependence on hidden register-access macros and `struct smc_local` from `smc91x.h`; Linux platform-device, workqueue, tasklet, GPIO, MII, netdevice, OF, and ACPI APIs. Optional board-specific resources include attribute memory and extra data bus mappings.
- **Integration role:** `smc_drv_probe()` allocates the netdev, derives bus-width/platform config, maps resources, toggles optional GPIO reset/power lines, probes the chip, requests IRQ, and registers the device. Runtime Tx uses a single pending-SKB plus tasklet-driven MMU upload; Rx drains chip FIFOs directly in IRQ context.
- **Risks / study notes:** Bank switching plus mixed tasklet/IRQ/workqueue locking is the main complexity point. The transmit path is serialized around one pending skb and MMU page allocation, which simplifies hardware usage but can constrain throughput and makes timeout recovery important. PHY configuration runs in workqueue context because reset/configuration sleeps; that split is essential when tracing link-state behavior.
