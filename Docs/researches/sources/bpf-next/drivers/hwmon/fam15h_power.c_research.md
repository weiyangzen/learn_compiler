# Research: sources/bpf-next/drivers/hwmon/fam15h_power.c

Source group: `group-001883-c9b2b972bfb2`
Grouped report: `Docs/researches/groups/group-001883-c9b2b972bfb2_research.md`

## `sources/bpf-next/drivers/hwmon/fam15h_power.c`
- Purpose: PCI hwmon driver for AMD Family 15h/16h CPU package power reporting, exposing power limit (`power1_crit`), instantaneous power (`power1_input` on supported models), and averaged accumulated-power readings when the CPU advertises accumulator support.
- Important symbols/configuration: `struct fam15h_power_data` holds TDP scaling parameters, per-compute-unit accumulator snapshots, and dynamic attribute-group contents; `is_carrizo_or_later()` changes bitfield widths; `power_period` is user-settable up to `MAX_INTERVAL` 1000 ms.
- Dependencies: PCI config-space reads across D18F4/D18F5 functions, x86 topology helpers, CPUID/MSR access (`MSR_F15H_CU_PWR_ACCUMULATOR`, `MSR_F15H_PTSC`), CPU hotplug-safe `cpus_read_lock()`, and `devm_hwmon_device_register_with_groups()`.
- Integration role: `probe()` tweaks a northbridge quirk, filters to the primary node with `should_load_on_this_node()`, computes scaling from TDP registers, builds only the supported sysfs attribute set, and then registers as hwmon.
- Risks and study notes: averaged power reads are blocking because `power1_average_show()` sleeps for `power_period`; correctness depends on topology assumptions that “core id == compute unit id”; the code silently returns `0` on several read failures in average sampling paths, so user-space may see bogus zeroes rather than errors; study `tweak_runavg_range()` because it mutates hardware state to compensate for older BIOS settings.
