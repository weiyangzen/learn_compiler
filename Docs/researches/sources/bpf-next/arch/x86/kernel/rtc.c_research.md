# Research: sources/bpf-next/arch/x86/kernel/rtc.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/rtc.c`
- Purpose: x86 RTC/CMOS accessors, persistent clock bridge, and fallback `rtc_cmos` platform-device registration.
- Important symbols/config: `rtc_lock`, `mach_set_cmos_time()`, `mach_get_cmos_time()`, `rtc_cmos_read()/write()`, `update_persistent_clock64()`, `read_persistent_clock64()`, `add_rtc_cmos()`. On `CONFIG_X86_32`, exported `cmos_lock` supports NMI-safe CMOS access protocol.
- Dependencies/integration: delegates actual RTC reads/writes to MC146818 helpers, respects pm-trace RTC abuse, and consults `x86_platform.legacy.rtc` before registering fallback device resources.
- Risks: CMOS access ordering and locking matter, especially on 32-bit NMI paths. Invalid RTC values are handled conservatively by zeroing the returned timespec or erroring the write.
- Study notes: most platform-specific behavior is abstracted behind `x86_platform.{get,set}_wallclock`.
