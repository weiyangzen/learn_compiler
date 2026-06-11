# Research: sources/bpf-next/tools/power/acpi/tools/pfrut/Makefile

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/tools/pfrut/Makefile`
Purpose: build/install recipe for the platform firmware runtime update tool.

Important symbols/configuration: adds `-Wall -O2`, defines `PFRUT_HEADER` to a quoted UAPI header path, links `-luuid`, installs `pfrut.8`.

Dependencies: shared ACPI tool rules and Linux UAPI header `include/uapi/linux/pfrut.h`.

Integration role: ties a userspace utility to kernel PFR update/telemetry ioctl ABI.

Risks/study notes: compile-time include path is injected via macro, so header layout changes would break the build.
