# Research: sources/bpf-next/drivers/net/ethernet/3com/typhoon.c

Source group: `group-002379-546e4faf0e47`
Grouped report: `Docs/researches/groups/group-002379-546e4faf0e47_research.md`

## `sources/bpf-next/drivers/net/ethernet/3com/typhoon.c`
Purpose: full PCI/netdev driver for 3Com 3CR990-family “Typhoon” NICs with firmware-managed rings, runtime/sleep images, NAPI Rx/Tx, ethtool, suspend/resume, and WoL.

Important symbols/configuration:
- Tunables: `rx_copybreak`, `use_mmio`, `multicast_filter_limit`.
- Ring sizing/constants: `TXLO_ENTRIES`, `RX_ENTRIES`, `COMMAND_ENTRIES`, `RXFREE_ENTRIES`, `TX_TIMEOUT`, `PKT_BUF_SZ`, `FIRMWARE_NAME`.
- Core state: `struct typhoon`, `struct typhoon_shared`, `struct rxbuff_ent`, `enum state_values`, `enum completion_wait_values`.
- PCI integration: `typhoon_pci_tbl`, `typhoon_card_info[]`, `typhoon_driver`.
- Firmware/runtime path: `typhoon_request_firmware()`, `typhoon_download_firmware()`, `typhoon_boot_3XP()`, `typhoon_start_runtime()`, `typhoon_stop_runtime()`.

Dependencies:
- Linux PCI, DMA, firmware loader, netdevice/NAPI/ethtool APIs.
- Descriptor/register/command definitions from `typhoon.h`.
- External firmware blob `3com/typhoon.bin`.

Integration role:
- Owns device discovery, coherent DMA ring allocation, firmware validation/download, runtime boot, descriptor management, interrupt/NAPI flow, and ethtool/WoL controls.
- Uses a command/response ring protocol to talk to the onboard 3XP processor rather than programming MAC datapath directly.

Risks:
- Busy-wait command path (`typhoon_issue_command`) spins for responses and is explicitly called out as ~8ms non-preemptable.
- Many comments warn that Hi Tx ring support is unimplemented; helpers like `typhoon_num_free_tx()` and completion logic assume only `txLo`.
- DMA mapping calls in Tx/Rx paths are not followed by explicit mapping-error checks in visible code.
- Firmware/ring interaction is highly endian/order-sensitive; correctness depends on `wmb()/rmb()/smp_wmb()` placement and byte-sized ring indices.
- Sleep/runtime transitions are fragile; several recovery/reset branches exist for firmware quirks (`TYPHOON_WAKEUP_NEEDS_RESET`).

Study notes:
- Good entry points: `typhoon_init_one()`, `typhoon_init_interface()`, `typhoon_start_runtime()`, `typhoon_poll()`, `typhoon_issue_command()`.
- The driver’s design is split between host-managed rings and firmware-managed behavior; understanding `indexes` ownership is key.
- Stats/link state are firmware queries, not simple MMIO register reads.
