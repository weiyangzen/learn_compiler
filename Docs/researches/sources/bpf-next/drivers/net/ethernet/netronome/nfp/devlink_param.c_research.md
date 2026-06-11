# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/devlink_param.c

Source group: `group-002603-f7936d0db093`
Grouped report: `Docs/researches/groups/group-002603-f7936d0db093_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/devlink_param.c`
- Purpose: exposes selected NSP HWinfo knobs as devlink generic parameters with translation between HWinfo numeric strings and devlink enums.
- Important symbols/configuration:
  - `struct nfp_devlink_param_u8_arg` centralizes HWinfo key name, defaults, value maps, and validation bounds.
  - `nfp_devlink_u8_args[]` defines two mappings:
    - `DEVLINK_PARAM_GENERIC_ID_FW_LOAD_POLICY` <-> `"app_fw_from_flash"`
    - `DEVLINK_PARAM_GENERIC_ID_RESET_DEV_ON_DRV_PROBE` <-> `"abi_drv_reset"`
  - Register/unregister via `nfp_devlink_params_register()` / `..._unregister()`.
- Dependencies:
  - `devlink` parameter framework and NFP NSP accessors (`nfp_nsp_open`, `nfp_nsp_hwinfo_lookup_optional`, `nfp_nsp_hwinfo_set`).
- Integration role:
  - Thin management-plane bridge between userspace devlink configuration and persistent board/firmware policy storage.
- Risks:
  - Mapping arrays are sparse and bounded manually; extending enums requires updating `max_*` and translation tables consistently.
  - Invalid HWinfo content is tolerated only if `invalid_dl_val` is defined; otherwise getter propagates an error.
- Study notes:
  - Read `nfp_devlink_param_u8_get/set/validate()` together; the pattern is intentionally generic and table-driven.
