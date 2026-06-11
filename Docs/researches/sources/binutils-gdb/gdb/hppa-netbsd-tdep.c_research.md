# Research: sources/binutils-gdb/gdb/hppa-netbsd-tdep.c

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/hppa-netbsd-tdep.c`
- Purpose: NetBSD/HPPA OS ABI layer adding signal-trampoline unwinding and core-file `.reg` support.
- Important symbols: `hppanbsd_mc_reg_offset[]` maps `mcontext` to GDB regnums; `hppanbsd_sigtramp_si4` defines an instruction-pattern trampoline unwinder; `hppanbsd_supply_gregset` supplies core-note registers.
- ABI/configuration: sigtramp unwinder computes `ucontext.uc_mcontext` by fixed offsets from signal frame (`sp - 0x280`, then `+128`, then `+40`); `.reg` note size is fixed at `44 * 4`.
- Dependencies/integration: reuses `hppabsd_init_abi`, `nbsd_init_abi`, `tramp-frame` machinery, `trad-frame`, and `regset` callbacks.
- Risks: unwinder relies on exact trampoline instruction bytes and fixed frame offsets from NetBSD headers/comments; only GPR core-note support is present in this file.
- Study notes: this is a good example of GDB’s pattern-based trampoline unwinding when DWARF is absent or insufficient.
