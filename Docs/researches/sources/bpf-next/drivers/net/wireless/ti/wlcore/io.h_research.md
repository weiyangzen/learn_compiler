# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/io.h

Source group: `group-002916-c491d8aaa3aa`
Grouped report: `Docs/researches/groups/group-002916-c491d8aaa3aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/io.h`
- Purpose: declares low-level I/O interfaces and defines the inline translated/raw read/write helpers that almost all wlcore hardware access goes through.
- Important symbols: partition register addresses, access range constants, interrupt-control prototypes, and the layered helpers `wlcore_raw_*`, `wlcore_*`, `wlcore_read_reg/write_reg`, `wlcore_read_hwaddr`, plus power control wrappers.
- Safety behavior: raw helpers refuse access after `WL1271_FLAG_IO_FAILED` and warn on most access while `WL1271_FLAG_IN_ELP` is set, except for `HW_ACCESS_ELP_CTRL_REG`. On bus errors they set the sticky `WL1271_FLAG_IO_FAILED` unless the device is already off.
- Integration role: command send/receive, event mailbox reads, debugfs memory access, and partition programming all funnel through these helpers. The helpers also centralize endian conversion for 32-bit register accesses.
- Dependencies: relies on `wl->if_ops` for actual bus transfers and on `wl->ops->convert_hwaddr()` for firmware-internal address conversion.
- Risks: these are hot-path primitives with sticky failure semantics, so one transport error can poison future I/O until recovery; the ELP constraint is strict and easy to violate in new code; power helpers only mirror interface callbacks and flag bits, not higher-level state transitions.
- Study notes: understand the difference between raw, translated, register-table, and firmware-hwaddr helpers; much of wlcore’s layering becomes clearer once these access tiers are separated.
