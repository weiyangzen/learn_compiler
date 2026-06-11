# Research: sources/bpf-next/arch/powerpc/platforms/pseries/plpks-sysfs.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/plpks-sysfs.c`
- Purpose: publishes PLPKS configuration under `/sys/firmware/plpks/config`.
- Key symbols/config: macro `PLPKS_CONFIG_ATTR` generates read-only sysfs attributes for version, object sizes, storage usage, supported policies, signed-update algorithms, and wrapping features; `plpks_config_create_softlink()` optionally links this config subtree elsewhere.
- Dependencies/integration/risk: depends entirely on getters in `plpks.c` and `firmware_kobj`; init runs only if `plpks_is_available()`. Code is straightforward, with lifetime centered on two kobjects and one attribute group.
