# Research: sources/bpf-next/fs/overlayfs/params.h

Source group: `group-003651-1ae38aea8b5e`
Grouped report: `Docs/researches/groups/group-003651-1ae38aea8b5e_research.md`

## `sources/bpf-next/fs/overlayfs/params.h`
Purpose: small header for mount-parameter parsing state and exported parameter helpers.

- Important symbols:
  - `struct ovl_opt_set` tracks which options were explicitly set, letting validation distinguish user intent from defaults.
  - `OVL_MAX_STACK` sets an overlay layer cap of 500.
  - `struct ovl_fs_context_layer` stores a lower-layer path plus its string form.
  - `struct ovl_fs_context` accumulates parsed mount state: upper/work paths, lower array, counts, explicit-option set, raw `lowerdir_all`, and casefold initialization state.
  - Prototypes for `ovl_init_fs_context()`, `ovl_free_fs()`, `ovl_fs_params_verify()`, `ovl_show_options()`, `ovl_xino_mode()`.
- Dependencies:
  - Consumed by `params.c` and `super.c`.
  - Uses `fs_context`/`fs_parser` types.
- Integration role:
  - Defines the transient state object passed from fs_context parsing into superblock construction.
- Risks:
  - `nr` includes data-only layers; callers must use `nr_data` carefully to avoid off-by-one/role confusion.
  - Explicit-option tracking directly affects conflict-resolution behavior.
- Study notes:
  - This header is mostly about mount-time state, not runtime overlay objects.
  - `OVL_MAX_STACK` influences validation, fsid sizing, and xino bit calculations elsewhere.
