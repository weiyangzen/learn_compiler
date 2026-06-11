# Research: sources/bpf-next/drivers/pinctrl/pinctrl-scmi.c

Source group: `group-003022-98773c946d3c`
Grouped report: `Docs/researches/groups/group-003022-98773c946d3c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-scmi.c`
- Purpose: generic SCMI-backed pinctrl driver. It exposes firmware-owned pins, groups, functions, and pin configuration through Linux pinctrl by delegating all operations to the SCMI pinctrl protocol.
- Important symbols/configuration:
  - Global protocol vtable pointer: `pinctrl_ops`.
  - `struct scmi_pinctrl`: device state, SCMI protocol handle, pinctrl descriptor, and a cached `functions` array.
  - Pinctrl ops: `pinctrl_scmi_get_group*`, `pinctrl_scmi_get_function*`, `pinctrl_scmi_func_set_mux()`.
  - Pin ownership ops: `pinctrl_scmi_request()` / `pinctrl_scmi_free()`.
  - Pinconf mapping layer: `pinctrl_scmi_map_pinconf_type*()`, `pinctrl_scmi_pinconf_get/set()`, `pinctrl_scmi_pinconf_group_get/set()`.
  - Allocation helpers: `pinctrl_scmi_alloc_configs()` / `pinctrl_scmi_free_configs()` choose stack vs heap for config arrays.
- Dependencies/integration:
  - Depends entirely on `SCMI_PROTOCOL_PINCTRL` via `handle->devm_protocol_get(...)`.
  - Uses generic pinctrl/pinconf helpers for DT mapping (`pinconf_generic_dt_node_to_map_all`).
  - Device is registered as an `scmi_driver`, not a platform driver.
- Integration role:
  - Thin translation layer from Linux pinctrl semantics to SCMI protocol calls (`count_get`, `name_get`, `group_pins_get`, `mux_set`, `settings_conf`, `settings_get_one`, etc.).
  - `pinctrl_scmi_get_pins()` builds local `pinctrl_pin_desc` entries from firmware-reported pin names/counts.
- Risks / caveats visible here:
  - `pinctrl_ops` is a global static pointer, so multiple SCMI pinctrl instances would share one protocol vtable implicitly.
  - `pinctrl_scmi_pinconf_set()` silently skips `PIN_CONFIG_PERSIST_STATE`; callers may think it was applied.
  - `pinctrl_scmi_get_function_groups()` lazily caches `func->groups` with heap allocation but never frees per-function groups explicitly; safe with devm-lifetime driver teardown, but worth noting.
  - The blocklist (`fsl,imx94`, `imx95`, `imx952`) hard-disables this driver on those machines even if SCMI advertises pinctrl.
- Study notes:
  - This file is almost entirely adaptation logic; the real hardware behavior lives in SCMI firmware.
  - `PIN_CONFIG_LEVEL` is special-cased: reads map to `SCMI_PIN_INPUT_VALUE`, writes map to `SCMI_PIN_OUTPUT_VALUE`.
  - Error normalization matters: SCMI `-EOPNOTSUPP` is translated to Linux pinctrl’s expected `-ENOTSUPP` on get paths.
