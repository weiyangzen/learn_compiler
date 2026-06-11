# Research: sources/bpf-next/tools/testing/selftests/filesystems/binderfs/binderfs_test.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/binderfs/binderfs_test.c`
Purpose: broad binderfs coverage: privileged/unprivileged mount and device creation, feature-file presence, namespace/idmap setup, and a threaded stress regression for binderfs device lifetime/UAF fixes.

Important symbols/configuration: namespace helpers `change_mountns`, `change_userns`, `change_idmaps`; robust fd-close macro `close_prot_errno_disarm`; core workflow in `__do_binderfs_test`; threaded regression `binderfs_stress`; and tests `binderfs_test_privileged`/`binderfs_test_unprivileged`. It validates `BINDER_CTL_ADD`, `BINDER_VERSION`, binder device deletion, `binder-control` protection, and feature files.

Dependencies/integration: binder kernel UAPI headers, namespace syscalls, idmap writing via `/proc/<pid>/{uid,gid}_map`, pthreads, and kselftest harness. This is a heavy integration test of binderfs, user namespaces, mount namespaces, and binder device ioctls.

Risks/study notes: there is a likely dead local `size_t len;` in `__do_binderfs_test`; otherwise structure is deliberate. The stress test opens 1000 binder devices, unmounts binderfs, then issues `BINDER_VERSION` from multiple threads to probe post-unmount lifetime safety. A key study area is the parent/child synchronization for userns idmap installation over a socketpair.
