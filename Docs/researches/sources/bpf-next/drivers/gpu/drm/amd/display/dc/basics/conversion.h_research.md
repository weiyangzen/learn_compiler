# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/conversion.h

Source group: `group-001377-12754a7ae67f`
Grouped report: `Docs/researches/groups/group-001377-12754a7ae67f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/conversion.h`
- Purpose: public interface for the conversion helpers in `conversion.c`.
- Important symbols/config: exports `fixed_point_to_int_frac()`, `convert_float_matrix()`, `reduce_fraction()`, and `convert_hw_matrix()`. Also defines `static inline unsigned int log_2(unsigned int num)` as a thin wrapper over `ilog2(num)`.
- Dependencies: includes `include/fixed31_32.h`; relies on `ilog2` being available from transitive kernel headers rather than including it directly here.
- Integration role: shared utility header for code that needs fixed-point/register conversion without depending on the full implementation details.
- Risks: `log_2()` inherits `ilog2` semantics, including undefined/problematic behavior for zero on many kernel call sites; the header itself does not document valid domains. API names are generic, so caller context matters when auditing usage.
- Study notes: this is a narrow contract layer; most behavioral details live in `conversion.c`, especially bit-layout conventions.
