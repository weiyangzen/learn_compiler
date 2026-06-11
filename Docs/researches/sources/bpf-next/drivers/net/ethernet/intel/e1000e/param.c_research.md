# Research: sources/bpf-next/drivers/net/ethernet/intel/e1000e/param.c

Source group: `group-002482-1b4fd8351a3d`
Grouped report: `Docs/researches/groups/group-002482-1b4fd8351a3d_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/param.c`
- Purpose: module parameter definition and validation layer for per-adapter runtime tuning such as interrupt moderation, interrupt mode, CRC stripping, power settings, and selected hardware workarounds.
- Important symbols/configuration:
  - Global module param `copybreak` controls small-packet copy threshold used in Rx paths.
  - `E1000_PARAM` macro builds per-board integer arrays plus `module_param_array_named`.
  - `struct e1000_option` and `e1000_validate_option()` implement common validation for boolean/range/list parameters.
  - `e1000e_check_options()` copies validated values into `adapter` fields and flags: `tx_int_delay`, `rx_int_delay`, `tx_abs_int_delay`, `rx_abs_int_delay`, `itr`, `itr_setting`, `int_mode`, `FLAG_SMART_POWER_DOWN`, `FLAG2_CRC_STRIPPING`, `FLAG_READ_ONLY_NVM`, etc.
- Dependencies:
  - Kernel module parameter API, netdevice/PCI logging, and driver flags/types from `e1000.h`.
  - Calls chip-specific helper `e1000e_set_kmrn_lock_loss_workaround_ich8lan()`.
- Integration role:
  - Called during probe after adapter basics are initialized; it transforms user/module arguments into concrete driver state before queue/ring setup and hardware reset.
  - Its `copybreak` output is consumed directly in `netdev.c` receive paths.
- Risks:
  - Option handling is per-board index with `E1000_MAX_NIC` limit; boards beyond that silently fall back to defaults after warnings.
  - `IntMode` validation dynamically allocates `opt.err` under `CONFIG_PCI_MSI`; allocation failure aborts option processing early.
  - Some validated settings are advisory until later code further normalizes them, especially `InterruptThrottleRate`.
- Study notes:
  - Best read alongside `netdev.c` to see where each field is consumed.
  - The ITR logic is split: this file parses policy/modes, while `netdev.c` computes and programs live values.
