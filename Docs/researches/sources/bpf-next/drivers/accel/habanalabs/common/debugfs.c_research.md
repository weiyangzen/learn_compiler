# Research: sources/bpf-next/drivers/accel/habanalabs/common/debugfs.c

Source group: `group-000978-7e6e0c1e1403`
Grouped report: `Docs/researches/groups/group-000978-7e6e0c1e1403_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/debugfs.c`
- Purpose: implements Habanalabs debugfs surface for runtime inspection and low-level control: CS/CB/userptr listings, VM/MMU inspection, raw memory access, power state, I2C/LED control, monitor dumps, state dumps, and optional NVMe direct-I/O debug hooks.
- Important symbols/configuration:
  - Show/write pairs like `command_buffers_show`, `command_submission_show`, `vm_show`, `mmu_show`, `userptr_lookup_write`, `mmu_ack_error_value_write`.
  - Memory access helpers: `hl_access_mem`, `hl_access_dev_mem_by_region`, `hl_access_host_mem`, `device_va_to_pa`.
  - Config-space access logging: `check_if_cfg_access_and_log()`, `hl_debugfs_cfg_access_history_dump()`.
  - Optional `CONFIG_HL_HLDIO` nodes expose `dio_ssd2hl`, `dio_stats`, `dio_reset`, `dio_hl2ssd`.
  - `hl_debugfs_list[]` is the table-driven registration list for the generic seqfile-backed nodes.
- Dependencies:
  - Pulls on many subsystems: context lookup, VM/MMU mapping state, CB/CS/job/userptr debug lists maintained elsewhere, CPUCP mailbox commands for I2C/LED, ASIC-specific DMA/monitor dump helpers, PCI power management, and debugfs/sysfs plumbing.
  - Includes hardware MMU definitions and optional direct-I/O support via `hldio.h`.
- Integration role:
  - This file is the operator/driver-debug observability layer. It exposes data structures populated by CS, context, memory-management, and device code, and lets developers inspect live queue, mapping, and register state.
  - `hl_debugfs_add_*` / `remove_*` helpers are called from the rest of the driver to maintain per-device lists.
- Risks:
  - Many nodes permit raw device memory/register access, I2C writes, LED control, power-state changes, and debug DMA reads; these are intentionally dangerous and gated only by debugfs exposure plus some runtime checks.
  - `hl_access_host_mem()` dereferences host physical memory via `phys_to_virt`; correctness depends on device address translation assumptions and IOMMU mode.
  - Debugfs reads walk live lists and hashes under mixed locking regimes; the code is careful, but these are observability paths over mutable state.
  - The DIO debug nodes are partially implemented: SSD-to-device exists, device-to-SSD returns `-EOPNOTSUPP`.
- Study notes:
  - Separate the file mentally into three groups: seqfile inspectors, imperative control/debug endpoints, and registration/lifecycle glue.
  - The config-access history ring is a useful clue for tracking unsafe debugfs register touches in the config BAR.
