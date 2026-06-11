# Research: sources/bpf-next/tools/testing/selftests/namespaces/ns_active_ref_test.c

Source group: `group-004638-89576b7dc882`
Grouped report: `Docs/researches/groups/group-004638-89576b7dc882_research.md`

## `sources/bpf-next/tools/testing/selftests/namespaces/ns_active_ref_test.c`
- Purpose: exhaustive lifecycle/regression suite for namespace active-reference counting, reopenability, parent propagation, bind mounts, open FDs, threads, and mixed namespace ownership.
- Important symbols/config: `FD_NSFS_ROOT`, `FILEID_NSFS`, manual `struct nsfs_file_handle` packing, `setup_userns()`, `get_userns_fd()`, `NS_GET_USERNS`, thread helper structs and worker functions.
- Dependencies/integration: this is the heaviest consumer of nsfs handle ABI and namespace helper routines in the directory; it complements `listns` tests by checking reopen semantics directly with `open_by_handle_at()`.
- Risks/study notes: very timing-sensitive and stateful, with many `fork()`/`pthread`/`usleep()` orderings. Several tests assume `ns_id` plus `handle_type` is sufficient to resurrect namespaces, so this file is a good place to study the intended nsfs handle contract.
