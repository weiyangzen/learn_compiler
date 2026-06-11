# Research: sources/binutils-gdb/gdb/amd64-nat.h

Source group: `group-000278-125ffdc19d02`
Grouped report: `Docs/researches/groups/group-000278-125ffdc19d02_research.md`

## `sources/binutils-gdb/gdb/amd64-nat.h`
Purpose: Declaration surface for the shared native AMD64 gregset helpers.

Important symbols/configuration:
- Exposes mutable globals for 32-bit and 64-bit gregset layouts.
- Declares `amd64_native_gregset_supplies_p`, `amd64_supply_native_gregset`, and `amd64_collect_native_gregset`.

Dependencies/integration:
- Included by OS-native backends such as NetBSD/OpenBSD to install host-specific mappings.

Risks:
- API design is stateful through globals, so ordering matters and concurrent multi-layout use would be fragile.

Study notes:
- Minimal header; the main thing to remember is that OS backends must populate the mapping globals.
