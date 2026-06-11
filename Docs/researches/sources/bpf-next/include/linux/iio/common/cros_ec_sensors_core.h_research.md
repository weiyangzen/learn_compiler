# Research: sources/bpf-next/include/linux/iio/common/cros_ec_sensors_core.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/common/cros_ec_sensors_core.h`
- Purpose: shared core state and APIs for ChromeOS EC-backed IIO sensors.
- Important symbols: axis indices, sample sizing constants, `cros_ec_sensors_capture_t`, `struct cros_ec_sensors_core_state`, and APIs for LPC/host-command reads, init/register, IRQ capture, push-data, host-command send, and generic read/write/avail handlers.
- Dependencies/integration: depends on ChromeOS EC command/protocol/sensorhub platform headers, IIO core, mutex/IRQ handling, and PM ops. The state bundles host command transport and calibration metadata.
- Risks: command serialization relies on `cmd_lock`; trigger-captured data is calibrated, so users comparing raw vs buffered paths must note that distinction.
- Study notes: this is a reusable core for multiple sensor frontends, not a concrete sensor driver.
