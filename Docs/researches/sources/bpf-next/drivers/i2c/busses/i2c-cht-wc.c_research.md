# Research: sources/bpf-next/drivers/i2c/busses/i2c-cht-wc.c

Source group: `group-001907-2e09848ac3ff`
Grouped report: `Docs/researches/groups/group-001907-2e09848ac3ff_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-cht-wc.c`
- Purpose: Intel Cherry Trail Whiskey Cove PMIC-integrated SMBus byte adapter plus nested IRQ-chip plumbing for the single external charger client behind it.
- Important symbols/config: adapter xfer `cht_wc_i2c_adap_smbus_xfer()`, threaded IRQ handler `cht_wc_i2c_adap_thread_handler()`, custom `i2c_lock_operations` to force lockdep depth 1, simple irqchip for client IRQ masking, model-specific `i2c_board_info` and `software_node` tables for charger ICs.
- Dependencies/integration: built on a parent PMIC `regmap`; probe instantiates one downstream charger client depending on `pmic->cht_wc_model`; uses an IRQ domain with one child IRQ and forwards events via `generic_handle_irq_safe()`.
- Risks/study notes: controller only supports SMBus byte data; adapter and client IRQ share the same PMIC interrupt source, so handler ordering and masking are delicate; probe-time board info is mutable (`board_info->irq` is assigned), which is fine here but notable for static data review.
