# Research: sources/bpf-next/include/linux/tc.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/tc.h`
- Purpose: TURBOchannel bus/device/driver definitions for platform and driver code.
- Important symbols: ROM header offsets (`TC_*`), `struct tcinfo`, `struct tc_bus`, `struct tc_dev`, `struct tc_driver`, ID matching via `struct tc_device_id`, helper `tc_get_speed()`, bus registration APIs.
- Dependencies: generic driver core/device/resource types, compiler helpers, architecture-supplied low-level functions `tc_preadb`, `tc_bus_get_info`, `tc_device_get_irq`.
- Integration role: standardizes enumeration and driver binding for TURBOchannel hardware while leaving some probing mechanics to architecture code.
- Risks/study notes: fixed-size vendor/name/firmware strings imply firmware-format coupling; `tc_get_speed()` derives frequency from `clk_period` using integer arithmetic, so readers should inspect truncation expectations.
