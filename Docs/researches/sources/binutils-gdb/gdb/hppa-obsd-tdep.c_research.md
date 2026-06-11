# Research: sources/binutils-gdb/gdb/hppa-obsd-tdep.c

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/hppa-obsd-tdep.c`
- Purpose: OpenBSD/HPPA OS ABI layer focused on core-file `.reg`/`.reg2` decoding.
- Important symbols: `hppaobsd_supply_gregset`; `hppaobsd_supply_fpregset`; `hppaobsd_iterate_over_regset_sections`; size constants for old OpenBSD and newer NetBSD/OpenBSD register notes.
- ABI/configuration: `.reg` is variable-sized via `REGSET_VARIABLE_SIZE`; older cores expose only minimal GPR state, newer ones include IPSW/SAR/space registers/CR26/CR27; `.reg2` carries 32 FP registers as 8-byte slots.
- Dependencies/integration: reuses `hppabsd_init_abi`, regset iteration hooks, and HPPA register numbering.
- Risks: dual-format support relies on note-length discrimination and hard-coded offsets; no signal-trampoline logic here, only core-note support.
- Study notes: this file complements `hppa-obsd-nat.c`: native ptrace vs post-mortem core decoding.
