# Research: sources/binutils-gdb/gdb/alpha-bsd-tdep.h

Source group: `group-000276-6db9cd109c61`
Grouped report: `Docs/researches/groups/group-000276-6db9cd109c61_research.md`

## `sources/binutils-gdb/gdb/alpha-bsd-tdep.h`
Purpose: header for Alpha BSD register marshalling helpers and exported NetBSD regset iteration API.

Important symbols/configuration:
- Declares `alphabsd_supply_reg/fill_reg` and `alphabsd_supply_fpreg/fill_fpreg`.
- Declares `alphanbsd_iterate_over_regset_sections` for core-file regset section enumeration.

Dependencies/integration:
- Includes `gdbarch.h`; forward-declares `regcache`.
- Bridges native/core readers with the Alpha BSD ABI helper layer.

Risks:
- Very small API surface, but correctness depends on caller/callee agreement on buffer layout and register numbering.

Study notes:
- This header is the seam between Alpha BSD ABI logic and the consumers in native/core support code.
