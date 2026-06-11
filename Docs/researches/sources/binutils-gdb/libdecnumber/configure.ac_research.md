# Research: sources/binutils-gdb/libdecnumber/configure.ac

Source group: `group-000517-7ee8c48fcd98`
Grouped report: `Docs/researches/groups/group-000517-7ee8c48fcd98_research.md`

## `sources/binutils-gdb/libdecnumber/configure.ac`
- Maintenance source for the configure logic. It defines the high-level build policy that Autoconf expands into `configure`.
- Important symbols/macros: `AC_INIT`, `AC_CONFIG_SRCDIR(decNumber.h)`, `AC_CONFIG_MACRO_DIR(../config)`, `AC_CONFIG_AUX_DIR(..)`, tool probes (`AC_PROG_CC`, `AC_PROG_RANLIB`), warning-policy macros (`ACX_PROG_CC_WARNING_OPTS`, `ACX_PROG_CC_WARNING_ALMOST_PEDANTIC`, `ACX_PROG_CC_WARNINGS_ARE_ERRORS`), integer-header synthesis (`GCC_HEADER_STDINT(gstdint.h)`), target canonicalization (`AC_CANONICAL_TARGET`), decimal-float selection (`GCC_AC_ENABLE_DECIMAL_FLOAT([$target])`), and output declarations for `config.h` and `Makefile`.
- Configuration exposed here matches the generated script: maintainer mode, decimal float enablement, host shared/PIE toggles, and `PICFLAG` derivation. `ADDITIONAL_OBJS` is conditionally populated with `$(bid_OBJS)` when BID format is selected.
- Dependencies are explicit: several critical behaviors come from custom GCC/binutils m4 macros under `../config`, not from this file alone. In particular, warning probing, decimal float policy, and `gstdint.h` generation depend on macro implementations not shown here.
- Integration role: this file ties libdecnumber into the broader GCC-style autotools ecosystem and codifies defaults that affect binary layout and linkage choices, especially decimal floating-point backend selection and PIC/PIE compilation mode.
- Risks and study notes: because logic is partly outsourced to custom macros, this file is necessary but not sufficient for understanding all configure behavior. Any change to warnings, decimal-float defaults, or generated integer headers should be made here or in the referenced m4 macros, never in the generated `configure`.
