# Research: sources/bpf-next/drivers/hwmon/Makefile

Source group: `group-001877-c7db5adc84e4`
Grouped report: `Docs/researches/groups/group-001877-c7db5adc84e4_research.md`

## `sources/bpf-next/drivers/hwmon/Makefile`
- Purpose: maps hwmon Kconfig symbols to concrete objects/subdirectories built under `drivers/hwmon`, including core files, individual drivers, composite objects, and nested directories.
- Important symbols/config:
  - Core: `obj-$(CONFIG_HWMON) += hwmon.o`, `obj-$(CONFIG_HWMON_VID) += hwmon-vid.o`.
  - Debug build knob: `ccflags-$(CONFIG_HWMON_DEBUG_CHIP) := -DDEBUG`.
  - Composite/shared builds:
    - `obj-$(CONFIG_SENSORS_LTC2947) += ltc2947-core.o`
    - `obj-$(CONFIG_SENSORS_NCT6775_CORE) += nct6775-core.o`
    - `nct6775-objs := nct6775-platform.o`
  - Subdirectory inclusion is configuration-gated: `occ/`, `peci/`, `pmbus/`.
  - Ordering comment at the top is meaningful: `asb100` then `w83781d` are intentionally listed early because they can override other drivers’ addresses.
- Dependencies:
  - Directly consumes the Kconfig symbols from `drivers/hwmon/Kconfig`.
  - Reflects additional structural dependencies not obvious from Kconfig alone, such as shared core objects reused by bus-specific frontends.
- Integration role:
  - This is the build-system manifestation of the hwmon menu: every enabled symbol becomes an object, composite object, or subdir here.
  - Provides the authoritative module/object filename mapping that should align with Kconfig help text.
- Risks:
  - Symbol/object mismatches are easy to introduce in such a long list; e.g. internal helper symbols must not accidentally become user-facing standalone modules unless intended.
  - Composite object naming requires attention: `nct6775` is a logical module built from `nct6775-platform.o`, while `nct6775-core.o` is separately gated.
  - Ordering-sensitive drivers at the top indicate probing conflicts can exist; changing order may alter runtime behavior.
- Study notes:
  - Use this file together with Kconfig when tracing “what gets built for symbol X”.
  - The handful of shared-core and subdirectory entries are the highest-signal parts; the rest is mostly one-symbol-to-one-object plumbing.
