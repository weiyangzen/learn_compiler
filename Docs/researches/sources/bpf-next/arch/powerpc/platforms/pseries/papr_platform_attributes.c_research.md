# Research: sources/bpf-next/arch/powerpc/platforms/pseries/papr_platform_attributes.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr_platform_attributes.c`
- Purpose: builds `/sys/firmware/papr/energy_scale_info/<id>/{desc,value,value_desc}` from `H_GET_ENERGY_SCALE_INFO`.
- Key symbols/config: on-demand `papr_get_attr()` fetches one attribute every read; boot-time `papr_init()` fetches all attributes, allocates one `papr_group` per returned ID, and conditionally omits `value_desc` if empty. Sizes are derived from packed hypervisor structs `h_energy_scale_info_hdr` and `energy_scale_attribute`.
- Dependencies/integration/risk: depends on `plpar_hcall_norets()`, `firmware_has_feature(FW_FEATURE_ENERGY_SCALE_INFO)`, sysfs/kobject APIs, and `firmware_kobj`. Risks visible in code: repeated hcalls per read, manual buffer growth/retry logic, some failure paths collapse to `-ENOMEM`, and `esi_buf_size` recalculation uses `CURR_MAX_ESI_ATTRS * max_esi_attrs`, which is worth re-checking when studying sizing.
