# Research: sources/bpf-next/tools/testing/selftests/drivers/platform/x86/intel/ifs/test_ifs.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/platform/x86/intel/ifs/test_ifs.sh`
Purpose: shell-based functional test for Intel In-Field Scan, covering module/sysfs presence, image loading, corrupted image rejection, per-CPU scans, sibling/all-CPU sweeps, and repeated same-CPU scans with platform-specific cooldowns. Important symbols: `check_cpu_ifs_support_interval_time()` derives family/model-dependent minimum intervals; `load_image()` writes `current_batch`; `ifs_test_cpu()` triggers `run_test` and logs `status/details`; `test_ifs_scan_available_imgs()` and `test_ifs_same_cpu_loop()` iterate across images and CPUs. Dependencies: `/sys/devices/virtual/misc/intel_ifs_*`, firmware under `/lib/firmware/intel/ifs_0`, `modprobe`, CPU hotplug sysfs, root privileges. Integration role: large environment-driven regression/validation script for the IFS driver and firmware interface. Risks/study notes: cleanup is aggressive and exits early on many failures; image corruption testing temporarily renames firmware files in place.
