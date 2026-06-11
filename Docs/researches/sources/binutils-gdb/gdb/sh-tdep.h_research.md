# Research: sources/binutils-gdb/gdb/sh-tdep.h

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/sh-tdep.h`
Purpose: shared SH target definitions used by core architecture code and OS/native adapters.

Important symbols: the master SH register-number enum, including pseudo-register numbers; `sh_corefile_regmap`; `sh_gdbarch_tdep` storing per-OSABI core regset layout and cached special types; declarations for `sh_corefile_supply_regset`, `sh_corefile_collect_regset`, and exported `sh_corefile_gregset`.

Dependencies: `gdbarch.h`; implemented mainly in `sh-tdep.c`.

Integration role: single source of truth for SH register numbering and SH-specific per-architecture extension data.

Risks: enum mixes raw, banked, DSP, and pseudo registers in one namespace, so consumers must know which ranges exist for a chosen machine variant.

Study notes: indispensable companion to `sh-tdep.c`; most magic register constants there come from this file.
