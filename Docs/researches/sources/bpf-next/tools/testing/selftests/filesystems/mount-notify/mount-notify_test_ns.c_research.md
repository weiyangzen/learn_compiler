# Research: sources/bpf-next/tools/testing/selftests/filesystems/mount-notify/mount-notify_test_ns.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/mount-notify/mount-notify_test_ns.c`
Purpose: same mount-notify event scenarios as the host variant, but explicitly from inside a user namespace and with extra permission checks on fanotify mark scope.

Important symbols/configuration: fixture stores both `orig_ns_fd` and `ns_fd`; setup verifies fanotify can mark the tmpfs inside the new userns but cannot mark the original root filesystem or original mount namespace. Test bodies mirror `mount-notify_test.c`.

Dependencies/integration: `setup_userns()` from `utils.h`, fanotify mark types `FAN_MARK_FILESYSTEM`, `FAN_MARK_MOUNT`, `FAN_MARK_INODE`, and mount-namespace notifications. This variant validates access-control boundaries in addition to event delivery.

Risks/study notes: structure is intentionally duplicated rather than abstracted, so differences are easy to audit: primarily setup-time authorization checks. Good comparison file for namespace-sensitive fanotify behavior.
