# Research: sources/bpf-next/drivers/hv/hv_debugfs.c

Source group: `group-001875-a2685a2a76a1`
Grouped report: `Docs/researches/groups/group-001875-a2685a2a76a1_research.md`

## `sources/bpf-next/drivers/hv/hv_debugfs.c`
- Purpose: debugfs-only fuzz/testing controls for Hyper-V devices, exposing per-device toggles and artificial microsecond delays on interrupt/message handling.
- Key symbols/config: root dentry `hv_debug_root`; `hv_debug_add_dev_dir()`, `hv_debug_rm_dev_dir()`, `hv_debug_init()`, `hv_debug_delay_test()`; file names `fuzz_test_state`, `fuzz_test_buffer_interrupt_delay`, `fuzz_test_message_delay`.
- Dependencies/integration/risk/study notes: operates on `struct hv_device` / `struct vmbus_channel` fields defined elsewhere and is consumed from normal event/message paths; risk is deliberate latency injection rather than correctness logic, and delay limits are capped at `1000` to bound disruption.
