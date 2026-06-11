# Research: sources/bpf-next/drivers/tty/synclink_gt.c

Source group: `group-003391-4ba711d8a632`
Grouped report: `Docs/researches/groups/group-003391-4ba711d8a632_research.md`

## `sources/bpf-next/drivers/tty/synclink_gt.c`
Purpose: PCI TTY driver for Microgate SyncLink GT-family adapters, with dual integration paths: Linux `tty` for serial userspace and optional generic HDLC `net_device` support when `CONFIG_HDLC` is enabled. It owns adapter discovery, register programming, DMA rings, interrupt handling, modem/GPIO ioctls, and self-tests.

Important symbols/configuration:
- PCI binding: `pci_table`, `pci_driver`, `init_one()`, `remove_one()`.
- Runtime state: `struct slgt_info` holds per-port tty state, PCI/register mapping, DMA rings, timers, counters, work item, and optional `netdev`.
- Wire format/DMA: `struct slgt_desc`, descriptor access macros, fixed `DMABUFSIZE`/`DESC_LIST_SIZE`, receive/transmit ring helpers.
- Modes and programming: `async_mode()`, `sync_mode()`, `program_hw()`, `change_params()`, `set_rate()`, `tx_set_idle()`.
- Fast paths: `slgt_interrupt()`, `isr_serial()/isr_rdma()/isr_tdma()`, bottom-half `bh_handler()`, receive paths `rx_async()/rx_get_frame()/rx_get_buf()`, transmit path `tx_load()/tx_start()/isr_txeom()`.
- Userspace control: tty ops table `ops`, many `MGSL_IOC*` ioctls, `CONFIG_COMPAT` 32-bit translation, `/proc` reporting via `synclink_gt_proc_show()`.

Dependencies:
- TTY core (`tty_port`, flip buffer APIs, line discipline refs).
- PCI/MMIO/IRQ/DMA APIs.
- `linux/synclink.h` and `linux/hdlc.h` for adapter-specific ABI and optional WAN/HDLC integration.
- Timers/workqueues/spinlocks for IRQ-to-bottom-half coordination.

Integration role:
- Registers a dynamic tty driver named `ttySLG*`.
- For HDLC-capable builds, also allocates/registers `hdlc_device` instances and arbitrates exclusive use between network and tty sides via `port.count`/`netcount`.
- Programs port-local register windows via `calc_regaddr()`, while sharing adapter resources across multiport boards.

Risks:
- `remove_one()` is empty, so PCI hot-remove / per-device teardown is not implemented in this visible code.
- `register_test()` appears to invert `init_error` assignment: `info->init_error = rc ? 0 : DiagStatus_AddressFailure;` looks opposite of the surrounding test flow.
- `change_params()` accumulates `ignore_status_mask` bits without first clearing it, so repeated termios changes can leave stale ignore behavior.
- Heavy mixing of IRQ context, timers, direct `bh_handler()` calls (`rx_timeout()`), and workqueue state flags makes race analysis important.
- Uses shared MMIO base across ports with port-specific offset arithmetic; any offset mistake affects multiple channels.

Study notes:
- Read this file as three layers: lifecycle/resource management, mode programming, then IRQ/DMA data flow.
- The receive side differs sharply by mode: async uses per-character status bytes; HDLC builds frames across DMA descriptors; raw/byte-sync delivers buffers directly.
- GPIO waiting is implemented with a local linked wait structure (`cond_wait`) rather than generic kernel completion primitives.
