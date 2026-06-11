# Research: sources/bpf-next/lib/test_kmod.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_kmod.c`
- Purpose: configurable misc-device-based stress driver for kernel module loading paths, especially `request_module()` and `get_fs_type()` under multi-threaded pressure.
- Important symbols: `enum kmod_test_case`, `struct test_config`, `struct kmod_test_device`, `struct kmod_test_device_info`; execution paths `run_request()`, `try_requests()`, `tally_up_work()`, sysfs attributes `trigger_config`, `config_*`, `test_result`; registration helpers for multiple misc devices.
- Dependencies/config: kthreads, module loader API, filesystem type lookup, miscdevice/sysfs, module params `force_init_test`, `start_driver`, `start_test_fs`.
- Integration role: driver-side backend for `tools/testing/selftests/kmod/kmod.sh`, allowing userspace to configure thread counts and trigger concurrent module loads.
- Risks/study notes: completion `kthreads_done` is reused across runs without explicit reinit in the shown code, so correctness depends on completion semantics after previous runs. `test_kmod_put_module()` sets `need_mod_put = true` even after putting, which reads like a bug or at least confusing bookkeeping.
