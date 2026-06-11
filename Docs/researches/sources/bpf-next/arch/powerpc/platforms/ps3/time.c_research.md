# Research: sources/bpf-next/arch/powerpc/platforms/ps3/time.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/ps3/time.c`
- Purpose: PS3 timebase and RTC setup. `ps3_calibrate_decr()` derives `ppc_tb_freq` from repository data; `ps3_get_boot_time()` combines LV1 RTC with OS-area delta; init registers an `rtc-ps3` platform device.
- Important symbols/config: `ppc_proc_freq` is set as `ppc_tb_freq * 40`, encoding PS3-specific processor/timebase ratio.
- Dependencies/integration: depends on `ps3_repository_read_be_tb_freq()`, `lv1_get_rtc()`, `ps3_os_area_get_rtc_diff()`, and `firmware_has_feature(FW_FEATURE_PS3_LV1)`.
- Risks/study notes: failures in timebase/RTC reads are fatal via `BUG_ON`. Only BE index 0 is queried for TB frequency.
