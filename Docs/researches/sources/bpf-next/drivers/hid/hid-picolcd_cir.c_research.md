# Research: sources/bpf-next/drivers/hid/hid-picolcd_cir.c

Source group: `group-001864-fe1ccf4886d6`
Grouped report: `Docs/researches/groups/group-001864-fe1ccf4886d6_research.md`

## `sources/bpf-next/drivers/hid/hid-picolcd_cir.c`
- Purpose: Consumer IR receiver support for PicoLCD devices using `rc-core` raw IR events.
- Important symbols/config: `picolcd_raw_cir()` decodes report payload into `struct ir_raw_event`, treating 16-bit network-order words with sign-as-pulse semantics and applying a first-interval quirk subtracting 15000us. `picolcd_init_cir()` registers an `RC_DRIVER_IR_RAW` device with `RC_PROTO_BIT_ALL_IR_DECODER`.
- Dependencies/integration: called from core raw-event path for `REPORT_IR_DATA`; uses `data->lock` and `PICOLCD_CIR_SHUN` to gate delivery while closed.
- Risks/study notes: payload parsing uses `raw_data[0]` as length after core strips the report ID, so malformed length fields can truncate/skip samples but are bounded by `size-1`. The timing quirk is protocol-sensitive and deliberately heuristic.
