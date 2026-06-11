# Research: sources/bpf-next/drivers/bluetooth/btmrvl_debugfs.c

Source group: `group-001072-834cdd0698b2`
Grouped report: `Docs/researches/groups/group-001072-834cdd0698b2_research.md`

## `sources/bpf-next/drivers/bluetooth/btmrvl_debugfs.c`
Purpose: debugfs control/status surface for the Marvell Bluetooth driver.

Important symbols/configuration:
- `struct btmrvl_debugfs_data` stores `config` and `status` directory dentries.
- Writable control files trigger command preparation through shared driver state: `pscmd`, `hscmd`, `hscfgcmd`.
- Read-only/live config exports include `psmode`, `gpiogap`, `hsmode`, and status values from `priv->adapter` / `priv->btmrvl_dev`.

Dependencies:
- debugfs, `btmrvl_drv.h`, and the Marvell main thread/command machinery (`btmrvl_prepare_command`, `main_thread.wait_q`).

Integration role:
- `btmrvl_debugfs_init()` is called after HCI registration in `btmrvl_main.c`; writes only stage state and wake the main service thread, which later sends the real vendor commands.
- `btmrvl_debugfs_remove()` tears down the subtree during card removal.

Risks:
- Debugfs writes directly mutate driver state without additional validation beyond integer parsing.
- No synchronization beyond existing driver thread model; concurrent writes could reorder command intentions.

Study notes:
- This file is thin glue, but it shows the user-facing toggles the Marvell driver expects: power-save mode, host-sleep enable, and host-sleep config.
