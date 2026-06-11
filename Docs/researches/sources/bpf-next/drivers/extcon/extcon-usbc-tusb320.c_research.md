# Research: sources/bpf-next/drivers/extcon/extcon-usbc-tusb320.c

Source group: `group-001285-4b70837d856e`
Grouped report: `Docs/researches/groups/group-001285-4b70837d856e_research.md`

## `sources/bpf-next/drivers/extcon/extcon-usbc-tusb320.c`
Purpose: TI TUSB320/TUSB320L USB-C CC controller driver combining extcon export with optional Type-C class and USB role-switch integration.

Important symbols/configuration:
- `struct tusb320_priv` stores regmap, extcon, variant ops, current attached state, optional `typec_port`, connector fwnode, and optional `usb_role_switch`.
- Variant abstraction:
  - `tusb320_ops` uses direct mode writes.
  - `tusb320l_ops` wraps mode changes by disabling/re-enabling the CC state machine and can read a revision register.
- `tusb320_check_signature()` validates the device signature by reading registers 0-7 in reverse order.
- `tusb320_state_update_handler()` reads `REG9`, checks/clears interrupt status, updates extcon state, and if Type-C support is enabled also updates orientation, mode, power/data roles, power opmode, and USB role switch.
- `tusb320_reset()` sets default mode and triggers soft reset, then probe re-reads state because reset may change attachment/polarity.
- `tusb320_typec_probe()` is optional and driven by a `connector` child node via `typec_get_fw_cap()`.

Dependencies/integration:
- Uses regmap I2C, extcon, Type-C class, optional connector firmware node, and USB role switch.
- DT compatible differentiates `"ti,tusb320"` and `"ti,tusb320l"` by attaching different ops tables.

Risks:
- Mode changes are forbidden while attached (`-EBUSY`), so external Type-C port-type requests can fail depending on cable state.
- Probe resets the chip after initial state sampling; that is deliberate but means attached-state side effects may change twice during startup.
- `usb_role_switch_set_role()` return is ignored in `tusb320_typec_irq_handler()`.
- Only polarity property is advertised via extcon; Type-C power/current details are kept in the Type-C subsystem, not extcon.

Study notes:
- The file cleanly separates extcon responsibilities (`tusb320_extcon_irq_handler()`) from richer Type-C behavior (`tusb320_typec_irq_handler()`).
- Accessory handling is limited to audio/debug interpretations; alt modes beyond that are not represented in visible code.
