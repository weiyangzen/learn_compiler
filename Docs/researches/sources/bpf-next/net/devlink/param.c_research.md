# Research: sources/bpf-next/net/devlink/param.c

Source group: `group-004055-d11aa960f609`
Grouped report: `Docs/researches/groups/group-004055-d11aa960f609_research.md`

## `sources/bpf-next/net/devlink/param.c`
- Purpose: implements devlink parameter registration, lookup, get/set netlink handlers, notification, and driverinit/default-value handling.
- Important symbols/config:
  - `devlink_param_generic[]` is the built-in catalog of generic parameter IDs/names/types.
  - Verification helpers:
    - `devlink_param_generic_verify()` enforces generic ID/name/type consistency.
    - `devlink_param_driver_verify()` prevents driver params from colliding with generic names/IDs.
  - Storage uses `xarray` of `struct devlink_param_item`, keyed by param ID.
  - Netlink serialization:
    - `devlink_nl_param_value_put()`
    - `devlink_nl_param_value_fill_one()`
    - `devlink_nl_param_fill()`
  - Netlink handlers: `devlink_nl_param_get_doit/dumpit`, `devlink_nl_param_set_doit`.
  - Driverinit lifecycle: `devl_param_driverinit_value_get/set()`, `devlink_params_driverinit_load_new()`.
  - Registration API: `devl_params_register/unregister()` and unlocked wrappers.
- Dependencies: `devl_internal.h`, generic-netlink reply helpers, extack helpers, xarray, driver callbacks embedded in `struct devlink_param`.
- Integration role:
  - Userspace sees params through `DEVLINK_CMD_PARAM_*`.
  - Drivers register parameter metadata/callbacks here.
  - Notifications reuse `DEVLINK_CMD_PARAM_NEW/DEL` to reflect changes or registration churn.
- Risks:
  - String values are copied with `strcpy()` after length validation; correctness depends on NLA payload being NUL-terminated as checked.
  - Driverinit values have special buffering rules (`driverinit_value_new_valid` vs committed value); reload sequencing matters.
  - Port params are currently stubbed as unsupported, despite netlink command presence.
  - Registration rollback is manual and only covers already-registered prefix.
- Study notes: follow `__devlink_nl_cmd_param_set_doit()` for the full validation path: locate param, verify type, parse/reset-default, validate value, check cmode, apply driver callback or stage driverinit value, then notify.
