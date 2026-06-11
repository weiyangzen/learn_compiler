# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-stm.c

Source group: `group-001903-037b207e257e`
Grouped report: `Docs/researches/groups/group-001903-037b207e257e_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-stm.c`
- Purpose: CoreSight STM source driver, bridging generic Linux STM packet APIs to CoreSight hardware and also exposing CoreSight sysfs control.
- Important symbols: large STM register map, `struct stm_drvdata`/`struct channel_space`, source ops `stm_enable()`/`stm_disable()`, generic STM callbacks (`stm_generic_packet`, `stm_generic_link`, `stm_generic_unlink`, `stm_generic_set_options`, `stm_mmio_addr`), probe path `__stm_probe()`, sysfs attributes for hardware events/ports/traceid, and AMBA/platform driver registration.
- Dependencies: generic STM subsystem (`struct stm_data`, `stm_register_device`), CoreSight source ops, trace-id allocator (`coresight_trace_id_get_system_id`), runtime PM/clocks, firmware resource parsing for a second “stimulus” region, and register/simple sysfs helpers.
- Integration role: it is both a CoreSight software trace source and a generic STM provider. The driver enables tracing via CoreSight path control but actual user payload writes come through the generic STM API into mapped channel windows.
- Risks: sysfs enable is limited to `CS_MODE_SYSFS`; packet emission truncates to hardware write granularity and only supports data/flag packets; `boot_nr_channel` module param can override probed port count without visible validation against hardware.
- Study notes: two MMIO regions matter: programming registers and per-channel stimulus space. `stm_generic_packet()` computes packet addresses by combining packet type bits with timestamp/guaranteed/marked flags.
