# Research: sources/bpf-next/drivers/hwmon/via-cputemp.c

Source group: `group-001898-816045b4bf7e`
Grouped report: `Docs/researches/groups/group-001898-816045b4bf7e_research.md`

## `sources/bpf-next/drivers/hwmon/via-cputemp.c`
- Purpose: per-CPU hwmon driver for VIA/Centaur processors, reading temperature and optional VID directly from model-specific registers.
- Important symbols: `struct via_cputemp_data` records the CPU id, selected temperature/VID MSRs, and VRM version; `temp_show()` and `cpu0_vid_show()` use `rdmsr_safe_on_cpu()` to fetch live values from the target core.
- Configuration/integration: `via_cputemp_init()` first matches supported CPU family/models, registers a platform driver, then uses `cpuhp_setup_state()` to create one platform device per online CPU; `via_cputemp_probe()` chooses the correct MSR addresses by family/model.
- Sysfs surface: each CPU gets `name`, `temp1_label`, `temp1_input`, and optionally `cpu0_vid` if the model exposes a VID MSR and `vid_which_vrm()` returns a valid VRM encoding.
- Risks/study notes: the driver treats the low 24 bits of the temperature MSR as a direct millidegree value with no extra interpretation visible here; hotplug bookkeeping is manual through a global `pdev_list`, so lifetime and cleanup logic matter when studying races.
