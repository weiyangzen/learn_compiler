# Research: sources/bpf-next/drivers/hwmon/pmbus/pmbus.h

Source group: `group-001895-546a1a2f191c`
Grouped report: `Docs/researches/groups/group-001895-546a1a2f191c_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/pmbus.h`
- Purpose: Shared PMBus internal header defining register enums, status bits, sensor classes, formats, driver info ABI, and helper prototypes/macros used by all PMBus drivers in this directory.
- Important symbols/config: `enum pmbus_regs`, `enum pmbus_data_format`, `enum vrm_version`, functionality bitmasks (`PMBUS_HAVE_*`), virtual register range (`PMBUS_VIRT_*`), and `struct pmbus_driver_info` callback contract.
- Dependencies/integration: This is the core interface between chip-specific drivers and `pmbus_core.c`. Regulator descriptor macros (`PMBUS_REGULATOR*`) encode common regulator integration patterns.
- Risks/study notes: Callback semantics matter: `-ENODATA` means “fall back to standard PMBus access,” while other negative errors suppress fallback. Many chip drivers in this set depend on that distinction.
