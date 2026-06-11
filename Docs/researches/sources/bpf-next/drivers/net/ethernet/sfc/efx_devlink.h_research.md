# Research: sources/bpf-next/drivers/net/ethernet/sfc/efx_devlink.h

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/efx_devlink.h`
- Purpose: devlink public declarations and custom version-string keys.
- Key symbols: custom version labels like `EFX_DEVLINK_INFO_VERSION_FW_MGMT_SUC`, `EFX_DEVLINK_INFO_VERSION_FPGA_REV`, `EFX_DEVLINK_INFO_VERSION_SOC_*`; lifecycle helpers `efx_probe_devlink_and_lock()`, `efx_fini_devlink_and_unlock()`.
- Dependencies: includes `net_driver.h` and `<net/devlink.h>`.
- Integration role: lets probe/remove and EF100 representor code interact with devlink without pulling in implementation details.
- Risks: version key naming becomes userspace ABI once exposed via devlink info.
- Study notes: small header, but the string constants matter for management tooling compatibility.
