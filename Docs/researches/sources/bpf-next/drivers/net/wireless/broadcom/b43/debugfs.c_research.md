# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/debugfs.c

Source group: `group-002772-170b190d76ca`
Grouped report: `Docs/researches/groups/group-002772-170b190d76ca_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/debugfs.c`
- **Purpose:** Debug-only debugfs interface for low-level inspection and manual control.
- **Important symbols/config:** Per-file handlers expose SHM and MMIO 16/32-bit read/write access, TX status log dumping, manual controller restart, LO calibration state dumping, and dynamic debug feature toggles.
- **Integration role:** Registered under a module root directory via `b43_debugfs_init()`/`exit()`, with per-device subdirectories from `b43_debugfs_add_device()`. All file I/O is serialized under `wl->mutex`.
- **Dependencies:** Requires `CONFIG_B43_DEBUG`; depends on helper APIs from unseen code such as `b43_shm_read*`, `b43_controller_restart()`, and LO/PHY structures.
- **Behavioral notes:** `b43_debugfs_read()` caches a generated 16 KiB text buffer per file until EOF; `b43_debug()` can force maximum module verbosity when any dynamic feature is enabled.
- **Risks:** The write interfaces permit direct SHM/MMIO modification, which is powerful but unsafe; bounds/alignment checks exist, but users can still destabilize hardware state. Manual restart is triggered by writing `'1'`.
- **Study notes:** This is observability and bring-up tooling, not part of the functional datapath. `txstat` and `loctls` are the highest-signal runtime diagnostics from visible code.
