# Research: sources/binutils-gdb/binutils/sysdump.c

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/sysdump.c`
Purpose: standalone dumper for SYSROFF object files that reads tagged records and prints a mostly human-readable structural dump. It combines generic byte/bit extraction helpers with generated SYSROFF swap/print logic.

Important symbols/configuration: global `file`, `addrsize`, `dump`, `indent`; low-level readers `getINT`, `getBITS`, `getCHARS`, `fillup`; dispatcher `getone`; structure walkers `module`, `dump_symbol_info`, `derived_type`. It includes generated code by defining `SYSROFF_PRINT` and `SYSROFF_SWAP_IN` before including `sysroff.c`, and relies on `sysroff.h` record definitions.

Integration role: diagnostic tooling for a niche object format, useful for validating BFD/sysroff support and inspecting encoded records. The wrapper around generated `sysroff.c` supplies local parsing state and special-cases block `tr`.

Risks/study notes: parsing is stateful and trusts record layout; malformed input can hit `fatal` in `getINT` or print partial garbage. There is at least one suspicious bound check in `getCHARS` (`oc + b > size` rather than `max`), so boundary reasoning deserves attention.
