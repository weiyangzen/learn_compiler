# Research: sources/bpf-next/kernel/time/time.c

Source group: `group-003940-4df7f1fc366c`
Grouped report: `Docs/researches/groups/group-003940-4df7f1fc366c_research.md`

## `sources/bpf-next/kernel/time/time.c`
- Purpose: user/kernel boundary for legacy and current time syscalls plus common time conversion helpers. It implements `time`, `stime`, `gettimeofday`, `settimeofday`, `adjtimex` variants and many exported jiffies/timespec conversion utilities.
- Important symbols: global `struct timezone sys_tz`; `do_sys_settimeofday64()` centralizes timezone/time setting; `get_old_timex32()` and `put_old_timex32()` bridge old 32-bit ABI; many exported helpers like `mktime64()`, `ns_to_timespec64()`, `timespec64_to_jiffies()`, `nsecs_to_jiffies64()`, `get_timespec64()`, `put_itimerspec64()`.
- Configuration gates: `__ARCH_WANT_SYS_TIME`, `CONFIG_COMPAT_32BIT_TIME`, `__ARCH_WANT_SYS_TIME32`, `CONFIG_COMPAT`, `CONFIG_64BIT` decide which syscall shims exist. Many conversion routines are compiled conditionally based on `HZ`, `BITS_PER_LONG`, and divisibility relations.
- Dependencies: relies on `ktime_get_real_seconds()`, `ktime_get_real_ts64()`, `do_settimeofday64()`, `do_adjtimex()`, `security_settime64()`, compat mode checks like `in_compat_syscall()`, and constants/macros from generated `timeconst.h`.
- Integration role: this is the syscall-facing layer over `timekeeping.c`; other kernel code consumes the exported conversion helpers and userspace ABI marshaling helpers.
- Risks: repeated user-copy code is ABI-sensitive; `settimeofday`/compat paths depend on strict microsecond-to-nanosecond validation; old 32-bit conversions can truncate or reinterpret fields; several helpers intentionally saturate to `MAX_JIFFY_OFFSET`, so callers must not assume exact arithmetic.
- Study notes: the file mixes two concerns: syscall ABI plumbing and generic time math. The exported helper set is broad, so it is also part of kernel-internal timing ABI.
