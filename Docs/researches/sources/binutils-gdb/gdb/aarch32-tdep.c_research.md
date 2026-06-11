# Research: sources/binutils-gdb/gdb/aarch32-tdep.c

Source group: `group-000272-60f4a37a7f58`
Grouped report: `Docs/researches/groups/group-000272-60f4a37a7f58_research.md`

## `sources/binutils-gdb/gdb/aarch32-tdep.c`
Purpose: lazy target-description provider for AArch32.

Important symbols/configuration:
- `static const_target_desc_up tdesc_aarch32_list[2];` caches two descriptions.
- `aarch32_read_description(bool tls)` indexes the cache by `tls` and calls `aarch32_create_target_description(tls)` on first use.

Dependencies: `gdbsupport/common-regcache.h` for `const_target_desc_up`, and `arch/aarch32.h` for target-description construction.

Integration role: consumers such as `aarch64-linux-nat.c` can select an AArch32 description dynamically for compat-mode inferiors without reconstructing XML/tdesc state repeatedly.

Risks:
- Cache is process-global static state with only two variants; if future AArch32 feature dimensions are added beyond `tls`, this design must expand.
- Assumes `bool` cleanly indexes `[0,1]`.

Study notes: this is a tiny but important “description selector”; the real register layout is hidden behind `aarch32_create_target_description`.
