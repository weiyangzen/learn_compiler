# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/file_reader.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/file_reader.c`
Purpose: file-backed dynptr functional test covering page-fault behavior, large reads, offset reads, dynptr adjustment, and sleepable task-work callback execution. Important symbols are `arrmap`, `struct elem`, huge globals `user_buf`/`tmp_buf`, `pid`, `err`, `run_success`, helpers `validate_file_read()`, `verify_dynptr_read()`, `task_work_callback()`, and LSM hooks `on_open_expect_fault()`/`on_open_validate_file_read()`; dependencies include `bpf_get_task_exe_file()`, `bpf_dynptr_from_file()`, `bpf_task_work_schedule_signal()`, and file dynptr discard, with risks around large global buffers, sleepable-context requirements, and precise offset/error expectations.
