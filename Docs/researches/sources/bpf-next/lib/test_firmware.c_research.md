# Research: sources/bpf-next/lib/test_firmware.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_firmware.c`
- Purpose: full-featured firmware-loader test interface exposing sysfs knobs and a misc device for sync, async, batched, partial, platform, and upload-path firmware exercises.
- Important symbols: global `test_fw_mutex`, `test_firmware`, `test_fw_config`, `struct test_config`, `struct test_batched_req`, `struct test_firmware_upload`; many `DEVICE_ATTR_*` nodes (`config_*`, `trigger_*`, `upload_*`, `read_firmware`, `test_result`); worker paths `test_fw_run_batch_request()`, `trigger_batched_cb()`, upload ops `upload_test_ops`.
- Dependencies/config: firmware core APIs (`request_firmware*`, `release_firmware`, `firmware_request_platform`, `firmware_upload_register`), miscdevice/sysfs, kthreads/completions, optional `CONFIG_EFI_EMBEDDED_FIRMWARE`.
- Integration role: canonical in-kernel firmware-loader exerciser, letting selftests or operators drive many loader edge cases without a real device driver.
- Risks/study notes: shared state is heavily mutex-protected, but async callbacks touch globals and test result aggregation is intentionally coarse. `upload_lookup_name()` uses prefix matching via `strncmp(name, tst->name, strlen(tst->name))`, so newline-terminated sysfs input and prefix collisions are worth noticing. Read this file as two subsystems: firmware request tests and firmware upload emulation.
