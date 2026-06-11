# Research: sources/bpf-next/net/atm/resources.c

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/atm/resources.c`
- Purpose: central ATM device registry and generic per-device ioctl/stat/address helpers.
- Important symbols: global `atm_devs` and `atm_dev_mutex`; `atm_dev_register()`/`atm_dev_deregister()` manage device lifetime; `atm_getnames()` returns interface numbers; `atm_dev_ioctl()` dispatches generic ATM/SONET/device-specific ioctls.
- Dependencies: proc/sysfs helpers, address management helpers from `addr.h`, dynamic module loading for `atm-device-%d`.
- Integration role: infrastructure layer underneath common/socket ioctl paths and device exposure.
- Risks: registration/unregistration has multi-step rollback and refcount requirements; `atm_dev_ioctl()` mixes generic commands, capability checks, compat delegation, and driver callbacks; `ATM_GETADDR` style commands use user-supplied lengths.
- Study notes: device deregistration first marks `ATM_DF_REMOVED`, removes from global list, then asynchronously releases VCCs. Stats zeroing uses atomic subtraction against snapshots.
