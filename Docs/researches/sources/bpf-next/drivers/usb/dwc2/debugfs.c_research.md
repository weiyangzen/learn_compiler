# Research: sources/bpf-next/drivers/usb/dwc2/debugfs.c

Source group: `group-003406-a66a9fd6335f`
Grouped report: `Docs/researches/groups/group-003406-a66a9fd6335f_research.md`

## `sources/bpf-next/drivers/usb/dwc2/debugfs.c`
Purpose: exposes DWC2 runtime internals through debugfs, including driver parameters, hardware parameters, role mode, register dumps, gadget endpoint state, FIFO layout, and USB test mode control.

Important symbols/configuration:
- Gadget-mode debug nodes under peripheral-capable builds:
  - `testmode` file with `testmode_write()` / `testmode_show()`
  - `state`, `fifo`, and per-endpoint files via `state_show()`, `fifo_show()`, `ep_show()`
- Generic nodes:
  - `params`
  - `hw_params`
  - `dr_mode`
  - `regdump` via `debugfs_regset32`
- `dwc2_regs[]` is a large static register catalog spanning common, device, and host register banks.

Dependencies/integration:
- Uses `usb_debug_root` as parent directory, aligning with broader USB debugfs layout.
- Pulls data directly from `hsotg->params`, `hsotg->hw_params`, endpoint arrays, and MMIO register space.
- `dwc2_debugfs_init()` allocates a `debugfs_regset32` with device-managed memory and installs the node tree; `dwc2_debugfs_exit()` removes it recursively.

Risks:
- Register dumps intentionally read registers from both host and device banks even though that can trigger mode mismatch interrupts; comments say accesses are ignored by hardware, but this is still a sharp edge.
- `testmode_write()` trusts string prefixes in a fixed buffer and does not explicitly NUL-terminate after `copy_from_user`; it relies on bounded `strncmp`, which is acceptable but subtle.
- Exposing full register state is powerful for debugging but broad in scope.

Study notes:
- This file is a practical map of what state maintainers expect to inspect during failures.
- `params_show()` and `hw_params_show()` are especially useful for understanding which policy knobs differ from silicon capabilities on a given platform.
