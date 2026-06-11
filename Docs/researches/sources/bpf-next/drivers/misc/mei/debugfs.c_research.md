# Research: sources/bpf-next/drivers/misc/mei/debugfs.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mei/debugfs.c`
- Purpose: debugfs inspection/control for MEI devices.
- Important symbols/config: show handlers `mei_dbgfs_meclients_show`, `...active_show`, `...devstate_show`; writable boolean file `allow_fixed_address` with custom write handler that also flips `override_fixed_address`.
- Dependencies: debugfs, seq_file, MEI internal state/locks, optional build under `CONFIG_DEBUG_FS`.
- Integration role: registered per MEI device to expose enumerated firmware clients, active host clients, current device/HBM/PG/PXP state, and a debug override for fixed-address matching.
- Risks: output intentionally bails or becomes partial when `dev_state != MEI_DEV_ENABLED`; the writable override can alter enumeration behavior for testing.
- Study notes: `mei_dbgfs_register()` creates a top-level directory named after the device and installs four files.
