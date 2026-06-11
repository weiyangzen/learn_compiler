# Research: sources/bpf-next/drivers/iio/chemical/sgp30.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/chemical/sgp30.c`
Combined driver for Sensirion SGP30 and SGPC3 gas sensors, using a background kernel thread to continuously run IAQ initialization/measurement and expose cached IAQ plus on-demand raw gas signals. Important symbols are `sgp_read_cmd()`, `sgp_measure_iaq()`, `sgp_iaq_threadfn()`, `sgp_check_compat()`, `sgp_init()`, and the `sgp_devices` table mapping product to channels. Dependencies include CRC8, I2C, kthreads, IIO direct mode, DT/I2C ID match tables, and sensor feature-set compatibility logic. Risks/study notes: `sgp_probe()` does not check `kthread_run()` for `ERR_PTR`; IAQ reads intentionally return `-EBUSY` during warmup/default-value windows; version gating is strict and tied to feature-set bit decoding macros.
