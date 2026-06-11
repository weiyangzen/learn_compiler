# Research: sources/bpf-next/tools/testing/selftests/filesystems/statmount/statmount_test_ns.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/statmount/statmount_test_ns.c`
Purpose: validates `STATMOUNT_MNT_NS_ID` and cross-namespace `listmount()`/`statmount()` use.

Important symbols/configuration: explicit result codes `NSID_PASS/FAIL/SKIP/ERROR`; `get_mnt_ns_id()` reads `NS_GET_MNTNS_ID`; `_test_statmount_mnt_ns_id*()` validate namespace ID reporting by mount ID and by mount fd, including disappearance after unmount; `validate_external_listmount()` inspects a child’s mount namespace from the parent using `mnt_ns_id`.

Dependencies: `statmount.h`, `../utils.h`, `linux/nsfs.h`, `kselftest.h`.

Integration role: proves the namespace-aware parts of the ABI work both internally and for external observers given a namespace ID.

Risks: includes a `sleep(60)` on failure to open an ns path, which is unusual and can stall the suite. Parent/child pipe coordination is simple but sensitive to unexpected exits.

Study notes: the key behavior is that `statmount(..., STATMOUNT_BY_FD)` stops reporting `STATMOUNT_MNT_NS_ID` once the referenced mount is detached/unmounted.
