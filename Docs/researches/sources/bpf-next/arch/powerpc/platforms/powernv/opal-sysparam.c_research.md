# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-sysparam.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-sysparam.c`
- Purpose: publishes OPAL system parameters as sysfs files under `/sys/firmware/opal/sysparams`.
- Important symbols/config: `struct param_attr`, shared `param_data_buf`, `opal_get_sys_param()`, `opal_set_sys_param()`, `sys_param_show()/store()`, `MAX_PARAM_DATA_LEN`, DT `/ibm,opal/sysparams` with `param-name`, `param-id`, `param-len`, `param-perm`.
- Dependencies: OPAL async get/set parameter APIs, sysfs, OF array/string parsing, a global mutex to serialize firmware buffer usage.
- Integration role: turns firmware-described system parameters into raw byte-oriented sysfs files with per-parameter modes derived from `param-perm`.
- Risks: store path truncates writes above 64 bytes but still programs `attr->param_size`; sysfs read/write are binary-ish memcpy operations, not textual conversion; the allocated `attr` array is not retained for later teardown.
- Study notes: permissions map to `OPAL_SYSPARAM_READ/WRITE/RW` low bits only.
