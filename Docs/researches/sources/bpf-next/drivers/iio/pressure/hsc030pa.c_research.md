# Research: sources/bpf-next/drivers/iio/pressure/hsc030pa.c

Source group: `group-001959-8afc646a1403`
Grouped report: `Docs/researches/groups/group-001959-8afc646a1403_research.md`

## `sources/bpf-next/drivers/iio/pressure/hsc030pa.c`
Purpose: shared core for Honeywell HSC/SSC pressure sensors, converting a 4-byte measurement frame into IIO pressure and temperature channels with property-driven pressure-range calibration. Important symbols/config: large `hsc_triplet_variants[]`/`hsc_range_config[]` tables, transfer functions `HSC_FUNCTION_A/B/C/F`, status validation in `hsc_measurement_is_valid()`, computed `p_scale`/`p_offset`, and exported `hsc_common_probe()`. Integration role: transport drivers only need to supply a `recv_cb`; this core owns regulator enablement, DT property parsing (`honeywell,transfer-function`, `honeywell,pressure-triplet`, optional explicit `pmin/pmax`), and triggered-buffer setup. Risks/study notes: invalid/stale/diagnostic status returns `-EAGAIN` without retry, and pressure accuracy depends entirely on matching board properties to the exact part nomenclature.
