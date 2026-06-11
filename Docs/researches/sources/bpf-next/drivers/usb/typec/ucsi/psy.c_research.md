# Research: sources/bpf-next/drivers/usb/typec/ucsi/psy.c

Source group: `group-003465-ffb0b8871b85`
Grouped report: `Docs/researches/groups/group-003465-ffb0b8871b85_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/psy.c`
- **Purpose:** Power-supply facade for UCSI connectors, exposing source/sink power state through the kernel power-supply class.
- **Important symbols:** `ucsi_psy_get_*()` property helpers, `ucsi_register_port_psy()`, `ucsi_unregister_port_psy()`, and `ucsi_port_psy_changed()`.
- **Dependencies:** UCSI connector cached status/PDOs, power-supply core, USB PD PDO/RDO decoding helpers.
- **Integration role:** Converts Type-C/UCSI state into charge type, USB type, online/status, voltage/current limits, scope, and live negotiated values for userspace and power frameworks.
- **Risks:** Logic only derives voltages/currents from fixed PDOs; PPS is included in `usb_types` but there is no visible PPS-specific reporting path. BC charger detail is intentionally coarse for non-PD modes because UCSI does not expose enough information here.
- **Study notes:** Values are all derived from cached `con->status`, `con->src_pdos`, and `con->rdo`; this file does no direct I/O. The property behavior changes noticeably for UCSI 2.0+ because sink-path state becomes visible.
