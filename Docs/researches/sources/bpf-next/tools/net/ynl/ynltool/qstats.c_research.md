# Research: sources/bpf-next/tools/net/ynl/ynltool/qstats.c

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/ynltool/qstats.c`
- Purpose: `ynltool qstats` implementation for raw display plus queue-balance and HW-GRO effectiveness analysis.
- Important symbols: global `scope`, `qstats_dump()`, plain/JSON printers for `netdev_qstats_get_list`, analysis helpers `compute_stats()`, `print_balance_stats[_json]()`, and command handlers `do_show()`, `do_balance()`, `do_hw_gro()`.
- Dependencies: `ynl.h`, generated `netdev-user.h`, `main.h`, `<math.h>`, `<net/if.h>`.
- Integration role: analytical consumer of generated netdev queue stats, converting dump replies into per-device/per-queue reports and derived metrics like coefficient of variation and normalized spread.
- Risks/study notes: `scope` is file-global mutable state across commands; fine for one-shot CLI but not reusable as a library. `do_balance()` skips a device/type block if the first queue lacks packet/byte presence, which can hide later active queues if kernel ordering ever changes.
