# Research: sources/bpf-next/tools/testing/selftests/mount/nosymfollow-test.c

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mount/nosymfollow-test.c`
- Purpose: validates remounting a filesystem with `MS_NOSYMFOLLOW` by checking symlink traversal, `readlink`, `realpath`, and `statfs` flag reporting inside new user/mount namespaces.
- Important symbols/config: `create_and_enter_ns()` creates a user namespace, maps caller IDs to root, then unshares mount namespace; `setup_symlink()`, `test_link_traversal()`, `test_readlink()`, `test_realpath()`, and `test_statfs()` form the assertions.
- Dependencies/integration: invoked by `run_nosymfollow.sh`; depends on namespace creation, tmpfs/ramfs mounting on `/tmp`, and `MS_NOSYMFOLLOW` / `ST_NOSYMFOLLOW` availability.
- Risks/study notes: this test uses hard-coded `/tmp/data` and `/tmp/symlink` paths in a private mount namespace; `open(LINK, 0, O_RDWR)` passes an odd argument pattern, but with flags `0` it effectively tests plain traversal behavior.
