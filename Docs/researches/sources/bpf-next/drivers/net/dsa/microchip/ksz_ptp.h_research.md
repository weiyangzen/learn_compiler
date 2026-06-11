# Research: sources/bpf-next/drivers/net/dsa/microchip/ksz_ptp.h

Source group: `group-002368-79217ac5eda6`
Grouped report: `Docs/researches/groups/group-002368-79217ac5eda6_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/ksz_ptp.h`
Internal PTP interface header with feature-gated declarations and fallback stubs when `CONFIG_NET_DSA_MICROCHIP_KSZ_PTP` is disabled.

Important symbols/configuration:
- `struct ksz_ptp_data`: PHC capability object, clock handle, pin config, locking, shadow clock time, and perout state.
- `enum ksz_ptp_tou_mode`: trigger-unit mode tracking.
- Function declarations for PHC registration, timestamping hooks, deferred TX worker, and PTP IRQ setup/free.
- In the disabled-config branch, most hooks become `NULL` macros or inline no-ops.

Dependencies/integration:
- Included by `ksz_common.h` and used transitively across the driver.
- The conditional API shape lets `ksz_switch_ops` wire PTP hooks even when the feature is compiled out.

Risks:
- The `NULL` macro substitution pattern means callers must tolerate absent callbacks exactly as done in `ksz_common.c`.
- Any mismatch between enabled/disabled struct expectations would be compile-time sensitive.

Study notes:
- This header is mainly about build-time feature shaping rather than runtime logic.
