# Research: sources/bpf-next/drivers/tty/ehv_bytechan.c

Source group: `group-003372-22407aa47cf3`
Grouped report: `Docs/researches/groups/group-003372-22407aa47cf3_research.md`

## `sources/bpf-next/drivers/tty/ehv_bytechan.c`
Purpose: ePAPR hypervisor byte-channel support spanning three interfaces: early debug console (`udbg`), normal printk console, and user-facing tty devices.

Important symbols/configuration: `struct ehv_bc_data` stores per-channel tty port, hypervisor handle, RX/TX IRQs, and TX circular buffer; `find_console_handle()` pulls stdout byte-channel info from device tree; `local_ev_byte_channel_send()` pads short transfers to the hypervisor ABI’s fixed minimum; console path uses `ehv_bc_console_write()`, tty path uses `ehv_bc_tty_*` ops plus `ehv_bc_tx_dequeue()` and RX/TX ISRs; early console is gated by `CONFIG_PPC_EARLY_DEBUG_EHV_BC`.

Dependencies: requires PowerPC ePAPR hypervisor calls (`ev_byte_channel_*`), OF/device-tree parsing, tty core, console framework, IRQ management, and platform driver matching on `"epapr,hv-byte-channel"`.

Integration role: bridges hypervisor byte channels into Linux console and tty infrastructure. The device-tree stdout byte channel becomes both preferred console and tty index 0, while other compatible nodes become additional `/dev/ttyEHV*` devices.

Risks: RX/TX flow control is emulated by enabling/disabling Linux IRQs because the underlying channel cannot mask interrupts itself; TX room reporting must stay consistent with the circular buffer contract; console writes spin until space is available; activation requests IRQs on first tty-port activation, so repeated open/close behavior depends on tty-port lifecycle correctness.

Study notes: separate the three layers mentally: `udbg`, console, tty. The key runtime path is buffer enqueue in `ehv_bc_tty_write()` plus deferred hypervisor drain in `ehv_bc_tx_dequeue()`.
