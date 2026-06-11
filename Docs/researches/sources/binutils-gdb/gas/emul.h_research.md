# Research: sources/binutils-gdb/gas/emul.h

Source group: `group-000209-4a0ea0469bdb`
Grouped report: `Docs/researches/groups/group-000209-4a0ea0469bdb_research.md`

## `sources/binutils-gdb/gas/emul.h`
- Purpose: defines the file-format emulation descriptor used by GAS.
- Important symbols/configuration: `struct emulation` carries the emulation name, init callback, label syntax flags, underscore/endian policies, fake-label name, and `format_ops` pointer. `this_emulation` is the active global.
- Dependencies: depends on `struct format_ops` being defined elsewhere and declares several concrete emulations (`mipsbelf`, `mipslelf`, `mipself`, `crisaout`, `criself`) plus `common_emul_init`.
- Integration role: central abstraction for format-specific frontend behavior chosen by GAS at startup.
- Risks: small bitfields (`leading_underscore`, `default_endian`) encode policy compactly but opaquely; consumers must know the sentinel meanings.
- Study notes: pair this with `emul-target.h` to see how concrete emulations are built.
