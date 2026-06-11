# Research: sources/bpf-next/tools/testing/selftests/efivarfs/efivarfs.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/efivarfs/efivarfs.sh`
Purpose: broad shell test suite for efivarfs create/delete/truncate/unlink semantics, filename validation, immutable-bit handling, and multi-open delayed-close behavior. Important symbols: `check_prereqs()` enforces root and mounted efivarfs; `test_create*`, `test_delete*`, `test_valid_filenames`, `test_invalid_filenames`, and `test_no_set_size` cover core file semantics; `setup_test_multiple()` creates named pipes to synchronize multi-process close ordering for deletion/create tests. Dependencies: root, mounted `/sys/firmware/efi/efivars`, `chattr`, helper binaries `create-read` and `open-unlink`. Integration role: high-value regression suite for efivarfs VFS behavior under ordinary and concurrent access. Risks/study notes: concurrency tests are subtle and pipe-based; failures can leave temp FIFOs or vars without cleanup.
