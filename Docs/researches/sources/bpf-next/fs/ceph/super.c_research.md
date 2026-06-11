# Research: sources/bpf-next/fs/ceph/super.c

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/ceph/super.c`
Purpose: CephFS superblock, mount, remount, unmount, mount-option parsing, fs-client creation/destruction, cache initialization, and module entrypoints.
Key symbols: super ops (`ceph_put_super`, `ceph_statfs`, `ceph_sync_fs`, `ceph_umount_begin`), fs-context parsing (`ceph_parse_mount_param`, `ceph_parse_source`, `ceph_get_tree`, `ceph_reconfigure_fc`), fs-client lifetime (`create_fs_client`, `destroy_fs_client`), cache setup (`init_caches`, `destroy_caches`), stopping blockers, and module params (`disable_send_metrics`, `enable_unsafe_idmap`, read-only mount syntax params).
Dependencies/integration: central coordinator across Ceph client/mon/mds/osd layers, fscache, fscrypt, debugfs, workqueues, subvolume-metrics cache, and VFS fs_context/superblock APIs.
Risks/study notes: mount-source parsing supports two syntaxes with fallback; remount only updates a narrow option subset; shutdown logic waits on dirty folios and blocker counters before `kill_anon_super`. Cache init/unwind order matters, and `compare_mount_options` relies on a memcmp boundary in `struct ceph_mount_options`.
