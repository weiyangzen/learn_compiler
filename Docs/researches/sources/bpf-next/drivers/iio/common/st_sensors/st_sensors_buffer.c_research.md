# Research: sources/bpf-next/drivers/iio/common/st_sensors/st_sensors_buffer.c

Source group: `group-001941-2d735b915b71`
Grouped report: `Docs/researches/groups/group-001941-2d735b915b71_research.md`

## `sources/bpf-next/drivers/iio/common/st_sensors/st_sensors_buffer.c`
Purpose: shared triggered-buffer read path for ST sensors. Important symbols: `st_sensors_get_buffer_element()` iterates active scan bits, aligns each destination field to storage width, and bulk-reads each channel register; `st_sensors_trigger_handler()` chooses hardware or software timestamp and pushes one buffered sample set. Dependencies: `regmap_bulk_read()`, active scan masks, IIO trigger polling, and `struct st_sensor_data` buffer storage from the unseen common header. Integration role: reusable bottom-half logic for ST sensor drivers that expose scan buffers. Risks: per-channel separate regmap reads can be expensive and may not guarantee a hardware-atomic sample unless BDU or equivalent was configured elsewhere. Study notes: the explicit `PTR_ALIGN()` is important because IIO scan storage may require padding between enabled channels.
