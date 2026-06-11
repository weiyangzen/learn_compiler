# Research: sources/bpf-next/drivers/hwmon/sch56xx-common.h

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/sch56xx-common.h`
- Purpose: shared header declaring SCH56xx regmap, virtual-register, and watchdog APIs.
- Important symbols: exported helpers for 8/12/16-bit virtual register reads/writes, regmap init and 16-bit regmap access, and watchdog registration.
- Dependencies/config: mutex and regmap types only; concrete implementation lives in `sch56xx-common.c`.
- Integration role: consumed by both `sch5627.c` and `sch5636.c` to keep chip-specific drivers thin.
- Risks/study notes: this interface exposes low-level mailbox helpers directly, so callers must enforce their own locking discipline.
