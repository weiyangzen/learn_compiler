# Research: sources/bpf-next/drivers/iio/proximity/cros_ec_mkbp_proximity.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/proximity/cros_ec_mkbp_proximity.c`
- Purpose: Platform IIO driver exposing a ChromeOS EC proximity switch through the MKBP event protocol.
- Key symbols: `struct cros_ec_mkbp_proximity_data`, `cros_ec_mkbp_proximity_query()` using `EC_CMD_MKBP_INFO`, `cros_ec_mkbp_proximity_parse_state()`, notifier callback `cros_ec_mkbp_proximity_notify()`, event push logic, and simple read/event-config IIO hooks.
- Dependencies/integration: depends on a parent `cros_ec_device`, registers a blocking notifier on the EC event chain, and exposes one `IIO_PROXIMITY` channel with threshold events.
- Risks/study notes: event direction is encoded as `FALLING` when proximity becomes true and `RISING` when it becomes false, so consumers must interpret “near/far” through that mapping rather than assuming generic direction semantics.
