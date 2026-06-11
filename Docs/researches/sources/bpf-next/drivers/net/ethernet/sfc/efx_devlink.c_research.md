# Research: sources/bpf-next/drivers/net/ethernet/sfc/efx_devlink.c

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/efx_devlink.c`
- Purpose: devlink integration for board/firmware info reporting, firmware flash updates, and EF100 devlink port registration for PF/VF representors.
- Key symbols: `efx_devlink_info_get()` aggregates board config, stored NVRAM versions, and running firmware versions; the `*_running_v2/v3/v4/v5()` helpers decode different `MC_CMD_GET_VERSION` output layouts; `efx_devlink_flash_update()` delegates to `efx_reflash_flash_firmware()`; under `CONFIG_SFC_SRIOV`, `efx_devlink_add_port()` registers PF/VF mports and supports VF MAC get/set via devlink port ops.
- Dependencies: uses devlink APIs, MCDI version/NVRAM helpers, EF100 MAE/mport metadata, RTC helpers for build dates, and reflash logic from `efx_reflash.c`.
- Integration role: `efx.c` creates/registers devlink during probe and tears it down during remove; EF100 representor code can attach devlink ports here.
- Risks: version parsing depends on varying MCDI output lengths and flags; devlink info intentionally suppresses per-call hard failures into a generic extack message; VF MAC devlink ops are only permitted on local VF mports.
- Study notes: read this together with `efx_reflash.c`; devlink in this driver is mostly management-plane plumbing around MCDI.
