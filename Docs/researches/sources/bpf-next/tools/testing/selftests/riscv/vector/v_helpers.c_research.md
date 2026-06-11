# Research: sources/bpf-next/tools/testing/selftests/riscv/vector/v_helpers.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/vector/v_helpers.c`
Purpose: shared helper library for vector selftests: capability detection, vector register length probing, and exec-based child launching.

Important symbols/configuration: `is_vector_supported()`, `is_xtheadvector_supported()`, `get_vr_len()`, and `launch_test()`. It uses hwprobe keys for standard vector and vendor T-Head extension detection.

Dependencies/integration: linked into multiple vector test binaries; depends on `riscv_hwprobe()` and vendor header `<asm/vendor/thead.h>`.

Risks: `launch_test()` encodes boolean flags as presence/absence of `"x"` argv values, which callers and callees must match exactly. `get_vr_len()` falls back to inline instruction probing for XTheadVector.

Study notes: this file abstracts away standard-vs-vendor vector differences so the tests can focus on state semantics.
