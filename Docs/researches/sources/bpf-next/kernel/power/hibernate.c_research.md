# Research: sources/bpf-next/kernel/power/hibernate.c

Source group: `group-003924-ccb306337d43`
Grouped report: `Docs/researches/groups/group-003924-ccb306337d43_research.md`

## `sources/bpf-next/kernel/power/hibernate.c`
- Purpose: top-level suspend-to-disk orchestration. It owns hibernation policy, platform hooks, resume-device discovery, `/sys/power/*` hibernation knobs, and the main `hibernate()` / `software_resume()` flows.
- Important symbols: `hibernation_mode`, `hibernation_ops`, `hibernate_acquire()/hibernate_release()`, `hibernation_available()`, `hibernate()`, `hibernation_snapshot()`, `hibernation_restore()`, `hibernate_quiet_exec()`, `software_resume_initcall()`, `hib_comp_algo`, `hibernate_compressor`.
- Configuration and interfaces: boot params `resume=`, `resume_offset=`, `hibernate=`, `noresume`, `resumewait`, `resumedelay=`, `nohibernate`; sysfs attrs `disk`, `resume`, `resume_offset`, `image_size`, `reserved_size`; module param `compressor`.
- Dependencies: heavily integrates with device PM (`dpm_*`), process freezing, console control, CPU hotplug/idle helpers, syscore suspend, swap/image helpers from `snapshot.c` and `swap.c`, and crypto acomp availability checks.
- Integration role: bridges policy and mechanism. It chooses platform vs shutdown/reboot/suspend/test-resume behavior, calls snapshot creation/loading, writes image flags consumed by `swap.c`, and exposes operational state to the rest of PM.
- Risks and study notes: many paths rely on strict sequencing and lock discipline around `system_transition_mutex`; `in_suspend` drives bifurcated control flow after low-level restore; compressor support is validated both on save and on resume; availability is blocked by lockdown, secretmem, and CXL memory activity.
