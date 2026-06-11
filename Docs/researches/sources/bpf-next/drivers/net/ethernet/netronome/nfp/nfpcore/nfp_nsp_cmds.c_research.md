# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nsp_cmds.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nsp_cmds.c`
- Purpose: small higher-level NSP command wrappers for identify and sensor reading.
- Important symbols/configuration: private `struct nsp_identify` mirrors the NSP identify response; `__nfp_nsp_identify()` converts it into public `struct nfp_nsp_identify`; `nfp_hwmon_read_sensor()` opens NSP, requests a sensor bitmask, and extracts the requested value.
- Dependencies/integration: directly uses `nfp_nsp_*` APIs from `nfp_nsp.c` and exposes helpers likely consumed by other driver subsystems.
- Risks: identify is available only for ABI minor >= 15. Sensor reads reopen NSP on every call, so repeated polling depends on NSP responsiveness and resource locking behavior.
- Study notes: good example of how protocol-specific response structs are translated into stable driver-facing structs.
