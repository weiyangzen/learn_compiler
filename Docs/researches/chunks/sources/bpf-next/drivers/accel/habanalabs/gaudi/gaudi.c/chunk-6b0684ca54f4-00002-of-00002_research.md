## `sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi.c`

This chunk is the backend wiring for Gaudi-specific queue/fence addressing, wait-command generation, state-dump formatting, a small sysfs exposure, and the final `hl_asic_funcs` vtable registration. It looks like the lower-level “ASIC personality” layer that binds generic Habanalabs core code to Gaudi register layouts and behaviors.

Important symbols and behavior:
- The opening switch tail maps Gaudi queue IDs, especially NIC queues, to `CP_FENCE2_RDATA_*` MMIO offsets and returns `CFG_BASE + offset`; this is part of fence-address resolution used by wait packet generation.
- `gaudi_add_mon_pkts()` emits three monitor configuration “msg short” packets for low address, high address, and payload, using `mmSYNC_MNGR_*` register layout and `mon_id`.
- `gaudi_gen_wait_cb()` builds a wait command buffer by resolving the fence address, programming monitor packets, arming the monitor, and appending a fence packet.
- `gaudi_reset_sob()` clears a sync object register and reinitializes its `kref`; `gaudi_get_device_time()` reads a 64-bit device timestamp from split upper/lower PSOC registers.
- `gaudi_map_pll_idx_to_fw_idx()` translates public Gaudi PLL IDs to firmware indices.
- `gaudi_gen_sync_to_engine_map()` and helpers read engine sync-object configuration registers and populate a hash table mapping sync IDs to TPC/MME/DMA engines for diagnostics/state dump.
- `gaudi_monitor_valid()`, `gaudi_fill_sobs_from_mon()`, `gaudi_print_single_monitor()`, and `gaudi_print_fences_single_engine()` format monitor/fence state into textual dumps.
- `infineon_ver_show()` exposes `cpucp_info->infineon_version` through sysfs, and `gaudi_add_device_attr()` registers device clock and VRM-related attributes.
- `gaudi_funcs` is the central dispatch table connecting the core driver to all Gaudi implementations; `gaudi_set_asic_funcs()` installs it into `hdev`.

Dependencies and integration role:
- Heavy dependence on register-definition macros (`mm*`), MMIO accessors (`RREG32`, `WREG32`), bitfield helpers (`FIELD_GET`), Linux allocation/hash/kref/sysfs APIs, and many Habanalabs core helpers such as `hl_snprintf_resize`, `hl_state_dump_free_sync_to_engine_map`, `hl_sync_engine_to_string`, `hl_sysfs_add_dev_clk_attr`, and DMA/MMU helpers.
- This code integrates three subsystems visible in the chunk: command submission/waiting, debug/state-dump introspection, and platform registration through `struct hl_asic_funcs`.

Risks and noteworthy edges:
- `gaudi_print_fences_single_engine()` allocates `statuses` with `SP_ENGINE_NUM_OF_QUEUES` elements but fills it using `SP_ENGINE_NUM_OF_FENCES`; if those properties differ, this is an out-of-bounds write/read risk.
- Several hooks are intentionally stubbed or disabled here: `gaudi_get_hw_block_id()`/`gaudi_block_mmap()` return `-EPERM`, `gaudi_ack_mmu_page_fault_or_access_error()` returns `-EINVAL`, and some setters/activity hooks return `0` without visible work. Callers must tolerate these no-op or unsupported paths.
- Queue-to-NIC offset derivation depends on enum ordering and bit-shift arithmetic like `(queue_id - base) >> 2`; any enum layout drift would silently misaddress hardware registers.
- `gaudi_add_sync_to_engine_map_entry()` silently ignores `0` and `0xffffffff` register values, treating them as invalid/unconfigured sync-object pointers.

Study notes:
- Follow the wait path starting at `gaudi_gen_wait_cb()` to understand how fence waiting is encoded into device command buffers.
- The state-dump path is self-contained in this chunk: init via `gaudi_state_dump_init()`, map generation via `gaudi_gen_sync_to_engine_map()`, then human-readable dump formatting via the monitor/fence printers.
- The `gaudi_funcs` table is the quickest index for the full Gaudi backend surface area; every major runtime operation is discoverable from that single struct.
