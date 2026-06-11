# Research: sources/bpf-next/drivers/char/ipmi/kcs_bmc.c

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc.c`
- Purpose: shared KCS BMC core that brokers hardware devices and consumer drivers.
- Important symbols: exported helpers for register access (`kcs_bmc_read_data`, `...write_status`, `...update_status`), interrupt dispatch (`kcs_bmc_handle_event`), exclusive client binding (`kcs_bmc_enable_device` / `disable_device`), and driver/device registration.
- Integration role: maintains global device and driver lists under `kcs_bmc_lock`; when a device or driver appears, it calls `drv->ops->add_device()` / `remove_device()` to connect them.
- Dependencies: relies on hardware-specific `kcs_bmc_device_ops` and consumer-side `kcs_bmc_client` / `kcs_bmc_driver`.
- Risks/study notes: only one active client may own a device at a time; add/remove callbacks are best-effort, with errors logged but not rolled back across already-processed drivers.
