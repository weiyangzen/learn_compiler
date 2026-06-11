# Research: sources/bpf-next/tools/testing/selftests/resctrl/resctrl.h

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/resctrl/resctrl.h`
Purpose: central ABI/header for the resctrl selftest binary. It defines shared constants, callback structs, measurement structs, and the public helper prototypes across the visible C files.

Important symbols/configuration: key structs are `user_params`, `resctrl_test`, `resctrl_val_param`, `fill_buf_param`, and `perf_event_read`. `ARCH_INTEL/AMD/HYGON` are bitmasks for test gating; `THROTTLE_THRESHOLD` and `MINIMUM_SPAN` encode benchmark policy.

Dependencies/integration: includes Linux perf, bits, compiler, and `kselftest.h`. All visible resctrl C files include this header.

Risks: `resctrl_val_param.filename` is fixed at 64 bytes, so callers writing longer names must be careful. The inline `cache_portion_size()` silently returns whole cache size when `full_cache_mask` has zero bits.

Study notes: this header expresses the suite’s architecture clearly: tests are callback objects run by a common harness.
