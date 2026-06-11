# Research: sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values.h

Source group: `group-001210-5e3b6f1bbdf1`
Grouped report: `Docs/researches/groups/group-001210-5e3b6f1bbdf1_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values.h`
- Purpose: shared ABI for NI route-value tables and the marker macros used inside them.
- Important symbols/configuration:
  - `B(x)`: converts a global NI signal constant into a dense table index by subtracting `NI_NAMES_BASE`.
  - `V(x)`, `I(x)`, `U(x)`: tag a register value as valid/tested, implemented-but-needing-test, or unimplemented.
  - `NI_ROUTE_VALUE_EXTERNAL_CONVERSION`: compile-time mode switch. Without it, `register_type` is `u8` and `I()` collapses to `V()`. With it, extra marker bits are preserved in `u16`, and `MARKED_V/I/U` become available.
  - `UNMARK(x)`: strips marker bits.
  - `Gi_SRC(val, subsel)`: encodes an M-series subselect bit into a counter source value.
  - `struct family_route_values { const char *family; const register_type register_values[NI_NUM_NAMES][NI_NUM_NAMES]; }`.
- Dependencies: `<linux/comedi.h>` for NI signal constants and sizes, `<linux/types.h>` for `u8/u16`.
- Integration role: defines the in-memory format used both by kernel-side route tables and by the conversion tooling.
- Risks:
  - Header guard macro is misspelled as `NI_ROUTINT`; harmless if consistent, but surprising.
  - Marker semantics differ between normal and external-conversion builds; code must know which mode it is in.
  - `Gi_SRC` assumes bit layout knowledge that is only valid for some hardware families.
- Study notes: this header is the key to understanding why tooling includes the same tables under a different compile mode.
