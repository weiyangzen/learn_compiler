# Research: sources/bpf-next/drivers/base/power/trace.c

Source group: `group-001056-068960ad4726`
Grouped report: `Docs/researches/groups/group-001056-068960ad4726_research.md`

## `sources/bpf-next/drivers/base/power/trace.c`
- Purpose: implements `pm_trace` crash-forensics by encoding suspend/resume trace hashes into RTC time fields that survive reboot on legacy x86 RTC hardware.
- Important symbols: hash-space constants `USERHASH`, `FILEHASH`, `DEVHASH`, `DEVSEED`; RTC encoder/decoder `set_magic_time()` and `read_magic_time()`; hash helper `hash_string()`; trace emitters `set_trace_device()`, `generate_pm_trace()`; post-boot reporting `show_file_hash()`, `show_dev_hash()`, `show_trace_dev_match()`; init hooks `early_resume_init()`, `late_resume_init()`.
- Dependencies: x86 legacy RTC availability via `x86_platform.legacy.rtc`, CMOS RTC accessors `mc146818_set_time()/get_time()`, PM notifier chain, global device PM list `dpm_list`.
- Integration role: low-level diagnostic path for systems that hang during suspend/resume before normal logging works; the file hashes static `__tracedata` entries and device names to make best-effort post-reboot attribution.
- Risks: intentionally destructive to RTC state; hash collisions are expected possibility; only useful on legacy RTC platforms; depends on devices still being enumerable after reboot to match hashes.
- Study notes: the design is deliberately lossy but reboot-persistent; `pm_trace_rtc_abused` tracks whether a warning should be printed after resume/hibernation.
