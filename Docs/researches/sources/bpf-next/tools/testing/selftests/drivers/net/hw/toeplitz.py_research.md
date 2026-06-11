# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/toeplitz.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/toeplitz.py`
Purpose: orchestrate Toeplitz verification across TCP/UDP, IPv4/IPv6, and optional RSS/RPS validation by driving the `toeplitz` C helper and remote traffic. Important symbols are `_get_irq_cpus()`, `_configure_rps()`, `_send_traffic()`, and the variantized `test()` function that normalizes RSS hash function/input transform state before invoking the binary. Dependencies are `NetDrvEpEnv`, `EthtoolFamily`, `NetdevFamily`, the built `toeplitz` executable, remote `socat`, RPS sysfs knobs, and driver queue/IRQ metadata. Risks/study notes: RPS tests require unused CPUs within the hardcoded `RPS_MAX_CPUS` range, the wrapper only reports receiver stdout/stderr rather than parsing it, and it relies on the helper’s nonzero exit to surface verification failures.
