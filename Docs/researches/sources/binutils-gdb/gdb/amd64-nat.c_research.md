# Research: sources/binutils-gdb/gdb/amd64-nat.c

Source group: `group-000278-125ffdc19d02`
Grouped report: `Docs/researches/groups/group-000278-125ffdc19d02_research.md`

## `sources/binutils-gdb/gdb/amd64-nat.c`
Purpose: Shared native-register marshaling for AMD64 hosts, especially for debugging both 64-bit and compat 32-bit inferiors using host gregsets.

Important symbols/configuration:
- Global pointers `amd64_native_gregset32_reg_offset` / `amd64_native_gregset64_reg_offset` are platform-supplied mappings.
- `amd64_native_gregset_reg_offset` selects 32-bit vs 64-bit mapping from `gdbarch_bfd_arch_info(...)->bits_per_word`.
- `amd64_supply_native_gregset` and `amd64_collect_native_gregset` move data between native gregset buffers and GDB `regcache`.
- 32-bit collection zero-extends legacy 32-bit GPRs and segment registers into 64-bit host slots before collecting.

Dependencies/integration:
- Used by OS-specific native backends after they install the right offset tables.
- Depends on `i386-tdep.h`, `amd64-tdep.h`, and `regcache`.

Risks:
- Correctness depends on external initialization of the global offset tables before use.
- The 32-bit path relies on little-endian layout assumptions and host struct compatibility.

Study notes:
- This file is intentionally generic; it does not know Linux/BSD layouts itself.
- The zero-extension logic is the key compat-mode detail.
