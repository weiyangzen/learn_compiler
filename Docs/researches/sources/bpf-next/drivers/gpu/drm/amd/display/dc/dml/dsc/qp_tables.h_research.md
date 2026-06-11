# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dsc/qp_tables.h

Source group: `group-001411-d8c6990abe42`
Grouped report: `Docs/researches/groups/group-001411-d8c6990abe42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dsc/qp_tables.h`
- Purpose: static data tables for DSC rate-control quantization parameters, indexed by chroma mode, bits-per-component, min/max flavor, and target bits-per-pixel.
- Important symbols: many `static const qp_table qp_table_<mode>_<bpc>bpc_<min|max>` objects, each containing `qp_entry` rows with `.bpp` and a 15-element QP set.
- Dependencies: relies on `qp_table`, `qp_entry`, and `qp_set` typedefs from `rc_calc_fpu.h`; there is no local include guard or local type definition.
- Integration role: read-only lookup backend for `get_qp_set()` in `rc_calc_fpu.c`.
- Risks: because this is a header full of `static const` definitions and no guard, every including translation unit gets its own copy, and include-order/type visibility must already be correct. Table indexing also assumes the caller uses the exact bpp step encoded here, typically 0.5 increments.
- Study notes: each row maps one target bpp to 15 QP thresholds. The data is split into “min” and “max” sets, which are later combined with offset tables to produce full DSC RC configuration.
