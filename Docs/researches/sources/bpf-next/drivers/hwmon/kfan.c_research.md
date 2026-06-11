# Research: sources/bpf-next/drivers/hwmon/kfan.c

Source group: `group-001886-b998161f702f`
Grouped report: `Docs/researches/groups/group-001886-b998161f702f_research.md`

## `sources/bpf-next/drivers/hwmon/kfan.c`
- Purpose: KEBA auxiliary-bus fan controller driver exporting fan fault/RPM plus PWM control from an FPGA IP block.
- Important symbols/config: `KFAN_STATUS_*` bits, `KFAN_TACHO_REG`, `kfan_count_to_rpm()`, `kfan_get_fault()`, `kfan_set_pwm()`, and the dynamically built `hwmon_channel_info` arrays inside `struct kfan`.
- Dependencies/integration: auxiliary bus (`keba.fan`), MMIO, hwmon `with_info`, and runtime capability detection from the status register (`REGULABLE`, `TACHO`).
- Risks: for non-regulable hardware, any nonzero PWM write is coerced to `0xff`; fault semantics differ depending on whether tachometer support exists; MMIO accesses are unlocked and assume simple hardware semantics.
- Study notes: probe-time status bits completely shape the exported ABI. If `KFAN_STATUS_TACHO` is clear, `fan_input` disappears but `fan_fault` still exists.
