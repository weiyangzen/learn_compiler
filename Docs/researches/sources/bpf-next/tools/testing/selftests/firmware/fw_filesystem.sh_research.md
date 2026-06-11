# Research: sources/bpf-next/tools/testing/selftests/firmware/fw_filesystem.sh

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/firmware/fw_filesystem.sh`
Purpose: validates firmware loading from filesystem paths, async/platform triggers, batched request interfaces, partial loads, and compressed firmware variants.

Important symbols/configuration: requires custom firmware path override; manipulates sysfs config files like `config_name`, `config_into_buf`, `config_partial`, `config_buf_size`, `trigger_batched_requests*`, `release_all_firmware`; `do_tests()` repeats request patterns across normal/missing/compressed scenarios; supports both XZ and ZSTD if configured and binaries are available.

Dependencies: `fw_lib.sh`, `xz`, `zstd` optionally, test_firmware sysfs driver interface.

Integration role: broadest firmware selftest script, covering normal request paths and batch APIs exposed by the kernel test driver.

Risks: large script with many sysfs side effects; assumes exact semantics of driver-specific configuration files. Uses shell string slicing for partial comparisons, so content is treated as text-like data.

Study notes: “nofile” tests are about avoiding hangs and wrong success, not just error codes. Compression helpers model both plain+compressed and compressed-only lookup precedence.
