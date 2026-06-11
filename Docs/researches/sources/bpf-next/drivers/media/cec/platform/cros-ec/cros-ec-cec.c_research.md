# Research: sources/bpf-next/drivers/media/cec/platform/cros-ec/cros-ec-cec.c

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/platform/cros-ec/cros-ec-cec.c`
- Purpose: CEC driver for ChromeOS Embedded Controller, with support for one or multiple EC-managed CEC ports and EC event-driven RX/TX completion.
- Important symbols: `struct cros_ec_cec_port`, `struct cros_ec_cec`, event handlers `handle_cec_message`/`handle_cec_event`, EC command wrappers for log addr/transmit/enable, DMI HDMI connector mapping, per-port init `cros_ec_cec_init_port`, and platform `probe/remove`.
- Dependencies/integration: depends on ChromeOS EC host commands/events, uses `cec_allocate_adapter`/`cec_register_adapter`, notifier registration per port, blocking notifier chain registration on the EC device, and optional suspend wake handling.
- Risks: port/connector mapping is DMI-table driven and must align with EC-reported port order; old firmware compatibility paths assume single-port behavior; partial probe failure requires unregistering already-registered ports correctly.
- Study notes: TX retries are handled by EC firmware, so the driver reports NACK failures with `CEC_TX_STATUS_MAX_RETRIES` to stop the core from retrying again.
