# Research: sources/bpf-next/security/tomoyo/file.c

Source group: `group-004204-e49b963ebe4e`
Grouped report: `Docs/researches/groups/group-004204-e49b963ebe4e_research.md`

## `sources/bpf-next/security/tomoyo/file.c`
- Purpose: implements file-related ACL storage, matching, auditing, and permission checks for path, path+number, path+path, mkdev, mount directives, plus execute-specific transition-preference capture.
- Important symbols/config: enum-to-MAC mapping tables (`tomoyo_p2mac`, `tomoyo_pn2mac`, `tomoyo_pp2mac`, `tomoyo_pnnn2mac`); union helpers (`tomoyo_compare_name_union()`, `tomoyo_compare_number_union()`); ACL writers/mergers (`tomoyo_update_*_acl()`); public permission entry points (`tomoyo_check_open_permission()`, `tomoyo_path_perm()`, `tomoyo_mkdev_perm()`, `tomoyo_path2_perm()`, `tomoyo_execute_permission()`, `tomoyo_write_file()`).
- Dependencies: condition-aware domain matching from `domain.c`, pathname canonicalization helpers (`tomoyo_realpath_from_path`, `tomoyo_encode`), number/name/group parsers, audit supervisor, and VFS metadata via `tomoyo_obj_info`.
- Integration role: this is the main enforcement layer for file-system operations and the parser backend for `file ...` policy lines. `tomoyo_execute_permission()` feeds exec transition preference back into `domain.c`.
- Risks: directory operations depend on trailing-slash normalization (`tomoyo_add_slash()`), so missing slash handling changes policy identity; merged ACLs bit-pack multiple permissions, making delete semantics subtractive rather than record-based; enforcement result is later relaxed to success when mode is not enforcing.
- Study notes: distinguish operation families by ACL struct: one-path, two-path, path+number, mkdev, mount. The writer dispatch in `tomoyo_write_file()` mirrors the matcher families.
