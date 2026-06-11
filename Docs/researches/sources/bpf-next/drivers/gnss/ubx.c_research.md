# Research: sources/bpf-next/drivers/gnss/ubx.c

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/gnss/ubx.c`
Purpose: u-blox serdev GNSS driver built on the generic GNSS serial layer, with regulator and optional GPIO setup.

Important symbols: `struct ubx_data` only stores `vcc`; `ubx_set_power()` toggles it for ACTIVE vs OFF/STANDBY. `ubx_probe()` allocates a generic `gnss_serial`, sets `GNSS_TYPE_UBX`, acquires `vcc`, optionally enables backup regulator `v-bckp`, deasserts optional `safeboot` and `reset` GPIOs, and registers.

Dependencies/integration: uses `serial.h`, serdev, regulators, optional GPIO descriptors, and OF matches for `u-blox,neo-*`.

Risks/study notes: all actual transport behavior is inherited from `serial.c`; this file is mostly board bring-up. Backup supply is enabled via `devm_regulator_get_enable_optional()` and left devm-managed rather than explicit remove-time disable logic.
