# Research: sources/bpf-next/arch/powerpc/platforms/pseries/power.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/power.c`
- Purpose: exposes the `auto_poweron` policy knob controlling UPS-related restart behavior.
- Key symbols/config: global `rtas_poweron_auto` is exported elsewhere and surfaced as a sysfs attribute; with `CONFIG_PM` disabled it creates a standalone `/power/auto_poweron`, otherwise it adds the file under the existing PM `power_kobj`.
- Dependencies/integration/risk: small sysfs-only file, but it influences `pseries_power_off()` in `setup.c`. Parsing is minimal `sscanf()`-based and only accepts `0` or `1`.
