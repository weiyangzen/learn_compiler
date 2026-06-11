# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_gnss.c

Source group: `group-002500-f03b743402d2`
Grouped report: `Docs/researches/groups/group-002500-f03b743402d2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_gnss.c`
- Purpose: GNSS support for E810T-class hardware, exposing the onboard u-blox receiver through the Linux GNSS subsystem and servicing it over AdminQ I2C operations.
- Important symbols: `ice_gnss_do_write()` handles the device-specific write chunking rule, `ice_gnss_read()` is the delayed worker that polls/read-drains GNSS bytes, and `ice_gnss_init()`/`ice_gnss_exit()` own lifecycle. User-facing GNSS ops are in `ice_gnss_ops`.
- Device protocol details: reads the big-endian length register at `ICE_GNSS_UBX_DATA_LEN_H`, caps reads to `PAGE_SIZE`, uses repeated-start for length fetches, and writes around the “cannot write a single byte” hardware limitation by splitting into 5-byte logical UBX transactions implemented as 4-byte I2C payloads plus address byte.
- Dependencies: Linux GNSS core (`gnss_allocate_device`, `gnss_register_device`, `gnss_insert_raw`), kthread worker APIs, and ICE AQ I2C helpers `ice_aq_read_i2c`/`ice_aq_write_i2c`. Presence detection uses `ice_read_pca9575_reg()` and time-sync/netlist capabilities.
- Integration role: optional ancillary feature on top of the NIC driver; `pf->gnss_serial` owns the worker context and `pf->gnss_dev` is the registered GNSS device.
- Risks: polling is perpetual while open because `ice_gnss_read()` always requeues itself; bad hardware responses only downgrade to debug/error logs. Read buffering is page-sized even if the device advertises more data. Open/write paths reject if GNSS flag/state is not fully initialized.
- Study notes: `ice_gnss_is_module_present()` is the hardware gate; it requires source timer ownership, GPS presence in netlist, and a PCA9575 presence pin indicating the module is installed.
