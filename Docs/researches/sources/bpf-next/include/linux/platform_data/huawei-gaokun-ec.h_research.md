# Research: sources/bpf-next/include/linux/platform_data/huawei-gaokun-ec.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/huawei-gaokun-ec.h`
- Public API for the Huawei Matebook E Go embedded controller support.
- Important symbols: UCSI read/write sizes, smart-charge buffer sizing, device names, opaque forward declarations, notifier registration helpers, generic EC read/write helpers, PSY helpers, and UCSI helpers such as `gaokun_ec_ucsi_get_reg()` and `gaokun_ec_ucsi_pan_ack()`.
- Dependencies are intentionally light; this is an interface header, not a layout/ABI description of on-wire packets beyond size constants.
- Integration role: shared contract for Huawei EC core, power-supply integration, and UCSI-facing code.
- Risks/study notes: fixed request/response sizes imply a rigid firmware protocol. The header exposes opaque `u8` buffers rather than typed packet structs, so field interpretation lives elsewhere and must stay synchronized.
