# Research: sources/bpf-next/drivers/pnp/pnpbios/proc.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/pnpbios/proc.c`
Purpose: procfs interface for raw BIOS-node access, ESCD dumps, config info, and legacy resource blobs. Important symbols: `pnpbios_proc_show()/write()` for current or boot configuration streams, `pnp_devices_proc_show()`, `escd_proc_show()`, and `pnpbios_interface_attach_device()` which creates per-node files under `/proc/bus/pnp` and `/proc/bus/pnp/boot`. Dependencies/integration: directly calls BIOS services and is only present when `CONFIG_PNPBIOS_PROC_FS` is enabled. Risks/study notes: writes bypass most normal driver bookkeeping and send raw node data back to the BIOS, so this is intentionally a sharp debugging/configuration tool.
