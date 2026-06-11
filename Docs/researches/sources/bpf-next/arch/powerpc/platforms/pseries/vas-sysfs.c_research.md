# Research: sources/bpf-next/arch/powerpc/platforms/pseries/vas-sysfs.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/vas-sysfs.c`
- Purpose: creates sysfs representation of VAS GZIP credit capabilities under a misc device-backed `vas0` hierarchy.
- Key symbols/config: `sysfs_pseries_vas_init()` registers `/sys/devices/virtual/misc/vas/vas0/gzip/{default_capabilities,qos_capabilities}`; `sysfs_add_vas_caps()` adds one capability directory per `vas_cop_feat_caps`; per-entry attributes expose `nr_total_credits`, `nr_used_credits`, and QoS-only `update_total_credits`.
- Dependencies/integration/risk: depends on `vas.h`, miscdevice registration, and `vas_reconfig_capabilties()` for runtime QoS updates. Study notes: kobject type selection is keyed by `caps->descriptor`; store path trusts userspace to supply the hypervisor-announced new credit total and returns `-EINVAL` on any reconfiguration failure.
