# Research: sources/bpf-next/drivers/ptp/ptp_sysfs.c

Source group: `group-003114-781d9e508c8a`
Grouped report: `Docs/researches/groups/group-003114-781d9e508c8a_research.md`

## `sources/bpf-next/drivers/ptp/ptp_sysfs.c`
- Purpose: generic sysfs surface for PHCs, including basic capability reporting, EXTS/PPS/PEROUT controls, FIFO dequeue, virtual-clock management, and dynamic pin attribute groups.
- Important symbols/config: top-level `ptp_group`, store handlers for `extts_enable`, `period`, `pps_enable`, `n_vclocks`, `max_vclocks`, and pin helpers `ptp_populate_pin_groups()` / `ptp_cleanup_pin_groups()`.
- Dependencies: PTP core internals from `ptp_private.h`, capability checks, device iteration, and virtual clock helpers from `ptp_vclock.c`.
- Integration role: exported `ptp_groups[]` becomes the common sysfs ABI for registered clocks; physical clocks can additionally get generated `/pins/*` attributes from their pin descriptors.
- Risks: sysfs `fifo` drains only the first queue in `ptp->tsevqs`; vclock creation/deletion mutates both child devices and the cached `vclock_index` array under a mutex; pin sysfs names are derived directly from `pin_config[i].name`, so uniqueness and lifetime of those names matter.
- Study notes: `ptp_is_attribute_visible()` is the feature gate that hides unsupported files based on `ptp_clock_info`; virtual-clock controls are intentionally hidden for already-virtual clocks.
