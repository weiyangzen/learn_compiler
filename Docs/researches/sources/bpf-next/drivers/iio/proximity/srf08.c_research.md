# Research: sources/bpf-next/drivers/iio/proximity/srf08.c

Source group: `group-001961-fe2450965356`
Grouped report: `Docs/researches/groups/group-001961-fe2450965356_research.md`

## `sources/bpf-next/drivers/iio/proximity/srf08.c`
- Purpose: I2C IIO driver for Devantech SRF02/SRF08/SRF10 ultrasonic rangers, with direct distance reads, triggered-buffer capture, and custom sysfs tuning for range/sensitivity where supported.
- Important symbols/config: `struct srf08_chip_info` supplies per-model defaults and allowed sensitivity tables; `srf08_read_ranging()` starts a ranging cycle, waits based on configured max range, polls software revision as the “ready” signal, then reads the first echo result; custom device attributes expose `sensor_max_range` and `sensor_sensitivity`.
- Dependencies/integration: matched by `"devantech,srf02"`, `"devantech,srf08"`, `"devantech,srf10"` and I2C IDs; requires SMBus byte/word operations; integrates with IIO direct mode and triggered buffers.
- Risks/study notes: adjustable range/sensitivity are tracked partly in driver state because hardware does not offer readable back-registers for those settings; the ABI uses custom sysfs attributes rather than standard channel info; readiness polling is heuristic and depends on revision reads becoming nonzero/non-255.
