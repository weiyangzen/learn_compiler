# Research: sources/bpf-next/drivers/macintosh/smu.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/smu.c`
Purpose: main SMU driver for PowerMac G5 systems, including command queueing, RTC, SMU-backed I2C, SDB partition extraction, sysfs platform exposure, and `/dev/smu`.

Important symbols/configuration: `struct smu_device`; low-level buffer `struct smu_cmd_buf`; global `smu`; command queue APIs `smu_queue_cmd()`, `smu_queue_simple()`, `smu_poll()`, `smu_spinwait_cmd()`; RTC helpers; I2C path `smu_queue_i2c()` and retry timer; partition reader `smu_get_sdb_partition()`; userland state `struct smu_private`.

Dependencies: OF/platform device APIs, low-memory allocation via `memblock`, GPIO feature calls, IRQs, cache flush helpers, miscdevice, timers, completions, list management.

Integration role: initializes very early from OF type `"smu"`, allocates a sub-2GB command buffer, drives the SMU doorbell protocol, later binds a platform driver for child exposure, and exposes userland access plus internal services to other kernel code.

Risks: several hard-coded hardware assumptions (`0x8000860c` doorbell buffer, GPIO base adjustments); `spinwait` parameter to RTC helpers is unused; some queue/list logic in I2C completion path is intricate and worth close audit; `/dev/smu` events mode is stubbed out.

Study notes: command completion validates ack by expecting bitwise-not of the original command byte; broken-NAP workaround temporarily forces `powersave_nap = 0`; partition data are materialized into OF properties named `sdb-partition-XX`.
