# Research: sources/binutils-gdb/gold/system.h

Source group: `group-000445-e7091aae96ad`
Grouped report: `Docs/researches/groups/group-000445-e7091aae96ad_research.md`

## `sources/binutils-gdb/gold/system.h`
- Purpose: portability shim for gold. It normalizes i18n macros, unordered container availability, and missing libc declarations across host toolchains/platforms.
- Important configuration behavior: when `ENABLE_NLS` is off, it predefines `_LIBINTL_H`/`_LIBGETTEXT_H` to avoid Solaris header conflicts and replaces gettext-family APIs with no-op/string-identity macros. When enabled, it includes `<libintl.h>` before `<clocale>` and defines `_`/`N_`.
- Container abstraction is macro-based: `Unordered_set`, `Unordered_map`, and `Unordered_multimap` map to `std::unordered_*`, `std::tr1::unordered_*`, GNU `ext/hash_*`, or finally `std::set`/`std::map` fallback. `reserve_unordered_map` is similarly abstracted to `rehash`, `resize`, or no-op.
- Compatibility helpers: adds missing hash support for `off_t` under some TR1 environments and for `std::string`/pointer types under `__gnu_cxx` hash maps. Declares `pread`, `ftruncate`, `ffsll`, `memmem`, and `strndup` when host headers lack them.
- Integration role: this header underpins many other gold headers by defining the unordered-map/set aliases used throughout the symbol table and related infrastructure.
- Study notes: because the fallback aliases `Unordered_*` to ordered containers, algorithmic behavior can change materially on constrained hosts even though semantics stay compatible.
- Risks: macro aliasing obscures the real container type in downstream code, which can hide performance assumptions; host-specific hash specializations and manually declared libc prototypes are portability-sensitive areas.
