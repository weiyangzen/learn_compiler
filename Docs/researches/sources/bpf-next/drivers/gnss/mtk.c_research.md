# Research: sources/bpf-next/drivers/gnss/mtk.c

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/gnss/mtk.c`
Purpose: Mediatek GNSS serdev driver built on the generic GNSS serial layer, primarily handling regulator-based power control.

Important symbols: `struct mtk_data` holds `vbackup` and `vcc`. `mtk_set_power()` maps GNSS serial PM states to simple regulator enable/disable operations; `mtk_probe()` allocates a `gnss_serial`, sets `GNSS_TYPE_MTK`, acquires regulators, optionally enables backup power, and registers with the generic serial helper.

Dependencies/integration: depends on `serial.h`, serdev, OF matching (`globaltop,pa6h`), and regulator APIs. PM hooks come from shared `gnss_serial_pm_ops`.

Risks/study notes: backup power is enabled only once at probe and disabled on remove/error; runtime PM only toggles `vcc`. No device-specific protocol setup is visible beyond transport and power management.
