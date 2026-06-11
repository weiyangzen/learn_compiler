# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_imem_ops.c

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_imem_ops.c`
- Purpose: exposes higher-level IMEM operations for WWAN sessions, control ports, devlink flashing, PSI ROM transfer, and blocking devlink reads/writes.
- Important symbols: `ipc_imem_sys_wwan_open/close/transmit`, `ipc_imem_sys_port_open/close`, `ipc_imem_sys_cdev_write`, `ipc_imem_sys_devlink_open/close/read/write`, `ipc_imem_sys_psi_transfer`.
- Dependencies/integration: bridges user-facing WWAN/control/devlink consumers to the lower IMEM channel machinery; ROM-phase PSI transfer bypasses normal pipe transport and uses MMIO scratchpad plus a completion handshake.
- Risks: `ipc_imem_sys_devlink_write()` tests `if (ret > 0)` after PSI transfer, so negative failures do not trigger the crash-signature path; `ipc_imem_sys_devlink_close()` decrements `nr_of_channels`, which is unusual given static channel definitions; read/write paths block on completions and are sensitive to missed IRQs.
- Study notes: this file is the best map of which APIs each upper layer should call in each modem phase; separate ROM-only PSI behavior from PIPE-based runtime/bootloader behavior when tracing issues.
