# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_debugfs.c

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_debugfs.c`
- Purpose: debugfs surface for runtime inspection and test hooks.
- Important symbols: debugfs show functions for BO list, FW metadata, trace config, boot mode, reset/firewall counters; writable controls for `dvfs_mode`, `fw_dyndbg`, log mark-read, profiling frequency, FW trace masks/level, forced recovery, engine reset/resume, DCT, and scheduler priority bands.
- Dependencies/integration: ties together `ivpu_fw`, `ivpu_jsm_msg`, `ivpu_pm`, `ivpu_hw`, GEM BO listing, DRM debugfs, PCI function reset, and optional fault injection.
- Risks/study notes: several write handlers mutate in-memory config before or without robust validation; some actions trigger `pci_try_reset_function()`. `fw_trace_config_show()` explicitly uses cached `vdev->fw` values because firmware GET_CONFIG is not working yet, so reads may not reflect hardware truth.
