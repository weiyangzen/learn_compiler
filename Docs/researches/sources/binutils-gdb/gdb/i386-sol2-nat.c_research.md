# Research: sources/binutils-gdb/gdb/i386-sol2-nat.c

Source group: `group-000317-e4a599ae1f8a`
Grouped report: `Docs/researches/groups/group-000317-e4a599ae1f8a_research.md`

## `sources/binutils-gdb/gdb/i386-sol2-nat.c`
- Purpose: Solaris x86 native `/proc` register packing/unpacking glue, with separate behavior for 64-bit-host and 32-bit-host builds.
- Important symbols: on LP64 hosts, `amd64_sol2_gregset64_reg_offset` and `amd64_sol2_gregset32_reg_offset` plus `amd64_*` supply/collect wrappers; on non-LP64 hosts, `regmap`, `supply_gregset`, `fill_gregset`, `supply_fpregset`, `fill_fpregset`; `INIT_GDB_FILE (amd64_sol2_nat)` publishes offset tables.
- Dependencies: Solaris `/proc` types from `<sys/procfs.h>`, gregset/fpregset layouts, amd64 helpers when building 64-bit GDB, generic i386/i387 helpers otherwise.
- Integration role: translates Solaris `/proc` register formats into GDB regcache format; the LP64 branch also sets global amd64 native offset tables for mixed-model debugging.
- Risks: behavior depends on the observer’s data model (`PR_MODEL_NATIVE`), and comments note 32-bit GDB cannot debug 64-bit Solaris targets through `/proc`; floating-point support on 32-bit uses only FSAVE-style state.
- Study notes: this is mostly marshalling code, not ABI policy. The split compile-time branches reflect Solaris `/proc` exposing observer-native layouts.
