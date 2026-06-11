# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/spl_custom_float.h

Source group: `group-001447-a92df736cd7c`
Grouped report: `Docs/researches/groups/group-001447-a92df736cd7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/spl_custom_float.h`
- Purpose: declares the custom-float format/value structs and the converter API.
- Important symbols: `struct spl_custom_float_format { mantissa_bits, exponenta_bits, sign; }` and `spl_convert_to_custom_float_format()`.
- Integration role: shared format contract for any code emitting packed floating-point register values.
- Risks/study notes: bit ordering is implicit in the implementation: mantissa in low bits, exponent above it, optional sign at the top; the persistent `exponenta` spelling is part of the exposed API.
