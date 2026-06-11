# Research: sources/bpf-next/tools/power/x86/intel-speed-select/isst-core.c

Source group: `group-004567-c7b832fd48cb`
Grouped report: `Docs/researches/groups/group-004567-c7b832fd48cb_research.md`

## `sources/bpf-next/tools/power/x86/intel-speed-select/isst-core.c`
- Purpose: backend-independent ISST service layer. It selects the platform ops table and provides generic wrappers, validation, and multi-step “process cTDP” assembly for the CLI/display code.
- Important symbols/config: `isst_ops`, `CHECK_CB`, `isst_set_platform_ops()`, `isst_get_process_ctdp()`, `isst_get_pbf_info()`, `isst_get_fact_info()`, and TRL/MSR helpers (`isst_get_trl`, `isst_set_trl`, `isst_set_trl_from_current_tdp`).
- Dependencies: `mbox_get_platform_ops()` and `tpmi_get_platform_ops()` provide the concrete implementations. This file also directly uses `/dev/isst_interface` MSR ioctls via `isst_send_msr_command()`.
- Integration role: it is the seam between `isst-config.c` and the two hardware backends. Display code consumes the filled `isst_pkg_ctdp` / `isst_pkg_ctdp_level_info` structures produced here.
- Risks: wrappers are process-terminating on missing callbacks, which simplifies the CLI but makes the layer hostile to reuse/testing. `isst_send_msr_command()` prints errors but still returns `0`, so callers can treat failed MSR accesses as success. `isst_get_process_ctdp_complete()` frees `ctdp_level` entries with `i < pkg_dev->levels`, while population loops use `i <= pkg_dev->levels`; that leaks the last processed level’s masks.
- Study notes: `isst_get_process_ctdp()` is the main orchestration routine to read first. It shows the expected backend contract order: levels -> control -> optional PBF/FACT -> TDP/power/coremask -> TRL buckets/ratios.
