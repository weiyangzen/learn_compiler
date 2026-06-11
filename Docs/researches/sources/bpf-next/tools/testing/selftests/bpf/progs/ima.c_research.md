# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/ima.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/ima.c`
Purpose: IMA helper tests collecting inode/file hashes and optional LSM denial behavior for selected events. Important symbols are globals controlling mode (`use_ima_file_hash`, `enable_bprm_creds_for_exec`, `enable_kernel_read_file`, `test_deny`, `monitored_pid`), ringbuf `ringbuf`, helpers `ima_test_common()`/`ima_test_deny()`, and three sleepable LSM programs; dependencies are `bpf_ima_inode_hash()`/`bpf_ima_file_hash()`, ringbuf helpers, and LSM attachment points, with risks tied to event gating and helper availability.
