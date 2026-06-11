# Research: sources/bpf-next/drivers/iio/pressure/mprls0025pa.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/mprls0025pa.c`
- Purpose: Shared Honeywell MPR series core implementing pressure conversion, scaling/offset ABI, reset GPIO handling, optional EOC IRQ waiting, and triggered buffer support.
- Key symbols: transfer-function tables `mpr_func_spec`, variant/range tables, `mpr_read_pressure()` status-byte protocol and 24-bit count extraction, `mpr_read_raw()`, and `mpr_common_probe()` property parsing plus scale/offset computation.
- Dependencies/integration: relies on bus-specific `struct mpr_ops`, optional regulator `"vdd"`, optional `"reset"` GPIO, optional IRQ, and IIO triggered buffers; exports namespace `IIO_HONEYWELL_MPRLS0025PA`.
- Risks/study notes: driver supports two DT configuration styles: explicit `pmin/pmax` or symbolic `"honeywell,pressure-triplet"`. Busy status returns `-EBUSY` rather than polling, so userspace may need retries.
