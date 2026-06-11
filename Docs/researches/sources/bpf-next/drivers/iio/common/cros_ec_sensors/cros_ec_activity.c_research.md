# Research: sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_activity.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_activity.c`
IIO event driver for EC-reported activities such as body detection and significant motion. Key symbols are event spec tables, `cros_ec_activity_sensors_read_raw()` for proximity state, event config readers/writers using `MOTIONSENSE_CMD_*ACTIVITY`, `cros_ec_activity_push_data()` translating EC events to IIO events, and dynamic channel construction in probe. Dependencies include `cros_ec_sensors_core`, EC command protocol structs, event APIs, and a sensorhub FIFO callback path rather than standard sampled data. Study notes: only known activities are materialized; unknown activity IDs are skipped with warnings, so ABI follows current EC enum knowledge.
