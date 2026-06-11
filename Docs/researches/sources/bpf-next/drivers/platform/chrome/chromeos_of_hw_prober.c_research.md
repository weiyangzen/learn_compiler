# Research: sources/bpf-next/drivers/platform/chrome/chromeos_of_hw_prober.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/chromeos_of_hw_prober.c`
Device-tree hardware prober for ChromeOS boards with interchangeable I2C components. It maps machine compatibles to `i2c_of_probe_component()` invocations using static `hw_prober_entry` tables and per-component options like regulator GPIO names and power-on delays. Integration is via a tiny self-created platform device/driver pair plus the `I2C_OF_PROBER` namespace. Study note: probe continues past most failures and only propagates `-EPROBE_DEFER`, so it is intentionally best-effort across multiple candidate components.
