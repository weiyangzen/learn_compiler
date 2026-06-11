# Research: sources/bpf-next/security/tomoyo/mount.c

Source group: `group-004204-e49b963ebe4e`
Grouped report: `Docs/researches/groups/group-004204-e49b963ebe4e_research.md`

## `sources/bpf-next/security/tomoyo/mount.c`
- Purpose: enforces `file mount` ACLs for mount/remount/bind/move/shared/private/slave/unbindable operations and formats corresponding audit records.
- Important symbols/config: special-operation name table `tomoyo_mounts`, matcher `tomoyo_check_mount_acl()`, internal permission path `tomoyo_mount_acl()`, and public entry `tomoyo_mount_permission()`.
- Dependencies: file-system type lookup (`get_fs_type()`/`put_filesystem()`), path resolution/canonicalization, generic ACL traversal/audit, and `tomoyo_obj_info` for mount target/device metadata.
- Integration role: converts Linux mount flag combinations into TOMOYO’s normalized policy vocabulary, then checks a `TOMOYO_TYPE_MOUNT_ACL` against device name, mountpoint, fs type, and flags.
- Risks: semantics differ based on `need_dev` (`0`, `1`, `-1`), with bind/move treating `dev_name` as a directory and some special operations ignoring it entirely; invalid combinations of propagation flags are rejected before policy lookup.
- Study notes: compare the normalization in `tomoyo_mount_permission()` with the textual serialization in `common.c:tomoyo_print_entry()` and `file.c:tomoyo_write_file()` to see the full parse/check/print cycle for mount ACLs.
