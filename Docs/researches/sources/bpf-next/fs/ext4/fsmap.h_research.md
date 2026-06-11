# Research: sources/bpf-next/fs/ext4/fsmap.h

Source group: `group-003570-09e68ec79afb`
Grouped report: `Docs/researches/groups/group-003570-09e68ec79afb_research.md`

## `sources/bpf-next/fs/ext4/fsmap.h`
- Purpose: declares ext4’s internal fsmap representation and the public ext4-side entry points used by `fsmap.c`.
- Important symbols/configuration: `struct ext4_fsmap`, `struct ext4_fsmap_head`, formatter callback typedef `ext4_fsmap_format_t`, query return codes `EXT4_QUERY_RANGE_ABORT/CONTINUE`, and special owner encodings `EXT4_FMR_OWN_*`.
- Dependencies: depends on generic `struct fsmap` and the `FMR_OWNER` / `FMR_OWN_*` namespace from the generic fsmap ABI.
- Integration role: provides the translation boundary between ext4 block-unit accounting and userspace byte-unit `fsmap` reporting, plus the callback shape used to emit results.
- Risks: owner constants are ABI-facing; changing them would break userspace interpretation. `ext4_fsmap` includes a `list_head`, so it is used both as a record and a list node, which matters when reasoning about lifetime in `fsmap.c`.
- Study notes: `fmr_physical` / `fmr_length` are stored in filesystem blocks internally and converted to bytes only at the userspace boundary.
