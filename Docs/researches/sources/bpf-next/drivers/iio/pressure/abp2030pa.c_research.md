# Research: sources/bpf-next/drivers/iio/pressure/abp2030pa.c

Source group: `group-001959-8afc646a1403`
Grouped report: `Docs/researches/groups/group-001959-8afc646a1403_research.md`

## `sources/bpf-next/drivers/iio/pressure/abp2030pa.c`
Purpose: shared core for Honeywell ABP2 pressure sensors, handling scaling math, status validation, direct reads, optional EOC IRQ completion, and triggered-buffer capture for pressure plus temperature. Important symbols/config: `abp2_func_spec[]` currently only defines `ABP2_FUNCTION_A`, the large `abp2_triplet_variants[]`/`abp2_range_config[]` tables, `abp2_get_measurement()`, `abp2_read_raw()`, and exported `abp2_common_probe()`. Integration role: bus drivers provide `abp2_ops` read/write callbacks and optional IRQ, while this core owns regulator enablement, property parsing (`honeywell,pressure-triplet` or explicit `pmin/pmax`), and IIO registration. Risks/study notes: the code comments document latch-up/error behavior as a real hardware concern, only one transfer-function family is implemented, and shared `rx_buf`/completion state means concurrency assumptions are worth checking if raw and buffered paths can overlap.
