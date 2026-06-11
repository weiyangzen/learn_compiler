# Research: sources/bpf-next/fs/binfmt_misc.c

Source group: `group-003528-9e763b4e4419`
Grouped report: `Docs/researches/groups/group-003528-9e763b4e4419_research.md`

## `sources/bpf-next/fs/binfmt_misc.c`
- Purpose: implements `binfmt_misc` binary handler registration/matching plus the pseudo-filesystem interface used to add/remove/enable handlers.
- Key flow: `load_misc_binary()` resolves the active per-userns `binfmt_misc`, finds a `Node` by extension or magic/mask (`search_binfmt_handler`/`get_binfmt_handler`), rewrites argv/interpreter state, optionally opens the target binary/interpreter (`MISC_FMT_OPEN_BINARY`, `MISC_FMT_OPEN_FILE`), and hands execution to the chosen interpreter. Registration parses `:name:type:offset:magic:mask:interpreter:flags` in `create_entry()`.
- Integration/risk notes: concurrency is managed by `entries_lock`, inode locking on the fs root, and `refcount_t users`; namespace behavior comes from lazy `user_ns->binfmt_misc` allocation in `bm_fill_super()`. Study the security-sensitive flags (`P/O/C/F`), `BINPRM_FLAGS_PATH_INACCESSIBLE` handling, and lifetime rules where removal unlinks dentries first and frees `Node` only after outstanding exec lookups drop refs.
