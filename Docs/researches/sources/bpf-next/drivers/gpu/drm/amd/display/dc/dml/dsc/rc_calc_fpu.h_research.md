# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dsc/rc_calc_fpu.h

Source group: `group-001411-d8c6990abe42`
Grouped report: `Docs/researches/groups/group-001411-d8c6990abe42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dsc/rc_calc_fpu.h`
- Purpose: public interface and data layout for DSC rate-control calculation.
- Important symbols: `struct rc_params` is the full result payload, including QP min/max arrays, offsets, quantization limits, fullness/xmit settings, and RC thresholds. Enums `colour_mode`, `bits_per_comp`, and `max_min` define the selector space. `QP_SET_SIZE`, `qp_set`, `qp_entry`, and `qp_table` support the lookup-table layer. `_do_calc_rc_params()` is the exported function.
- Dependencies: includes `os_types.h` and `<drm/display/drm_dsc.h>` for kernel and DSC types.
- Integration role: this header is the contract between DSC users and the implementation/data files (`rc_calc_fpu.c` and `qp_tables.h`).
- Risks: raw integer fields expose hardware-tuned values without extra validation or units. The `qp_table` typedef is consumed by a separate data header, so include discipline matters.
- Study notes: `qp_table` is a typedef for an array of `struct qp_entry`, which is why the data header can define `static const qp_table ...` tables directly.
