# Research: sources/bpf-next/drivers/usb/typec/ucsi/ucsi_glink.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi_glink.c`
- Purpose: Qualcomm PMIC GLINK-backed UCSI transport driver. It bridges the generic UCSI core to a PMIC GLINK mailbox, plus optional per-port orientation GPIOs.
- Important symbols: `struct pmic_glink_ucsi` holds GLINK client state, completions, registration work, and `read_buf`; `pmic_glink_ucsi_read()` and `pmic_glink_ucsi_locked_write()` implement request/response transport; `pmic_glink_ucsi_ops` binds this into `ucsi_create()`.
- Dependencies: Qualcomm PMIC GLINK (`pmic_glink_send`, `devm_pmic_glink_client_alloc`), Qualcomm PDR service state notifications, generic UCSI core, Type-C mux/orientation APIs, firmware child nodes for `"reg"` and optional `"orientation"` GPIOs.
- Integration role: probe allocates the UCSI object, loads SoC quirks from `of_match_device()`, discovers connector GPIOs, registers a GLINK client, and defers `ucsi_register()`/`ucsi_unregister()` based on PD service up/down events via `register_work`.
- Risks: response parsing is version-sensitive and partially heuristic before registration; `pmic_glink_ucsi_read_ack()` silently drops nonzero `ret_code`; registration state uses both `state_lock` and unlocked `ucsi_registered`; `remove()` only unregisters UCSI and relies on managed cleanup ordering for destroy/unregister correctness.
- Study notes: notable quirks are `UCSI_NO_PARTNER_PDOS`, `UCSI_DELAY_DEVICE_PDOS`, and `UCSI_USB4_IMPLIES_USB`; notification path reads fresh CCI on `UC_UCSI_USBC_NOTIFY_IND` instead of trusting the indication payload.
