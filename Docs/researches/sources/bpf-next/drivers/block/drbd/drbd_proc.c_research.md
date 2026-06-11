# Research: sources/bpf-next/drivers/block/drbd/drbd_proc.c

Source group: `group-001062-26d53c4e73bf`
Grouped report: `Docs/researches/groups/group-001062-26d53c4e73bf_research.md`

## `sources/bpf-next/drivers/block/drbd/drbd_proc.c`
- Purpose: `/proc` reporting for DRBD. It renders high-level device state plus optional detailed sync/verify progress and cache statistics through `seq_file`.
- Important symbols/configuration:
  - `drbd_seq_show` is the main formatter. It prints version/build info, iterates `drbd_devices`, shows connection/role/disk states, counters, queue/write-ordering indicators, and out-of-sync data.
  - `drbd_get_syncer_progress` and `drbd_syncer_progress` compute and print sync/verify progress, estimated finish time, rolling/long-term speed, and optional sector-position details.
  - `seq_printf_with_thousands_grouping` formats K/sec rates for readability.
  - Output depth is controlled by `drbd_proc_details`; level `>=1` prints more progress/cache detail, `>=2` adds blocked-on-activity-log count.
- Dependencies/integration:
  - Depends on DRBD state enums/string helpers, bitmap counters, per-device sync markers, `first_peer_device(device)->connection`, and LRU-cache stats printers.
  - Uses `seq_file`, procfs, IDR iteration, and RCU.
  - It is read-only observability glue for operators, complementary to the richer netlink status paths in `drbd_nl.c`.
- Risks:
  - Many values are intentionally approximate/racy snapshots; comments call out race windows and estimation-only math.
  - Progress math is carefully structured to avoid overflow/divide-by-zero on 32-bit systems; protocol or bitmap-scale changes could invalidate those assumptions.
  - Output format is effectively user ABI for scripts and tooling reading `/proc/drbd`.
- Study notes:
  - Compare this with `nla_put_status_info` in `drbd_nl.c`: procfs is human-oriented, netlink is structured and richer.
