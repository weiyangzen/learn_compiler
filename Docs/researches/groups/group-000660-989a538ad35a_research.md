## `sources/binutils-gdb/sim/testsuite/cris/c/mmap3.c`
Purpose: validate anonymous `mmap` rounding for a short request (`0x4c`) by writing at offsets `0` and `8191`; deps are libc/syscalls from `<sys/mman.h>`. Integration role is a page-size/permission sanity test for the CRIS Linux simulator; main risk/study point is that it hard-codes an 8 KiB page assumption and treats `NULL` and `MAP_FAILED` as failures.

## `sources/binutils-gdb/sim/testsuite/cris/c/mmap4.c`
Thin macro wrapper over unavailable `mmap1.c`; it only sets `MMAP_FLAGS` to `MAP_PRIVATE|MAP_DENYWRITE` and marks the test as Linux-only. Study note: this file exists to confirm simulator tolerance of ignored `MAP_DENYWRITE`, but the actual assertions live outside the visible subset.

## `sources/binutils-gdb/sim/testsuite/cris/c/mmap5.c`
Primary configurable mmap test harness: opens its own executable, stats it, optionally reserves/unmaps an address, then remaps the file at `b` with macro-controlled size/prot/flags and checks for a known embedded string using `memmem`. Important symbols are the `MMAP_*` override macros and `MMAP_TEST_BAD_ORIG`; integration role is shared infrastructure for fixed-address and oversized-file mappings, with risks around page-size assumptions, self-file availability, and GNU-specific `memmem`.

## `sources/binutils-gdb/sim/testsuite/cris/c/mmap6.c`
Variant of `mmap5.c` that keeps the first anonymous mapping (`NO_MUNMAP`), disables `MAP_FIXED`, and asserts the second mapping must not reuse `b`. Role: check non-fixed address selection semantics when a requested address is already mapped; risk is tight coupling to `mmap5.c` macro contract.

## `sources/binutils-gdb/sim/testsuite/cris/c/mmap7.c`
`mmap5.c` specialization that rounds both reservation and file mapping sizes up to the next 8 KiB boundary and uses `MAP_FIXED`. Purpose is to ensure file mappings larger than the underlying file still succeed when page-aligned; study note is explicit dependence on the CRIS 8 KiB-page model.

## `sources/binutils-gdb/sim/testsuite/cris/c/mmap8.c`
`mmap5.c` specialization forcing an anonymous fixed mapping at address `0`, retaining it, then remapping `8192` bytes fixed at the same address and asserting `a == b == 0`. Integration role is a corner-case probe for null fixed mappings; major risk is deliberate reliance on behavior that normal hosted runtimes often treat specially.

## `sources/binutils-gdb/sim/testsuite/cris/c/mprotect1.c`
Negative test for unsupported `mprotect`: it expects simulator-side diagnostic output (`#xerror`) but also tolerates runtime `ENOSYS`. Important config is the expected stdout/stderr transcript in comments; role is simulator error-path coverage rather than libc behavior.

## `sources/binutils-gdb/sim/testsuite/cris/c/mprotect2.c`
Wrapper around `mprotect1.c` with `#sim: --cris-unknown-syscall=enosys-quiet`; purpose is to verify the quiet-`ENOSYS` policy suppresses trap output while letting user code print `ENOSYS` and `xyzzy`. Dependency and behavior are entirely inherited from `mprotect1.c`.

## `sources/binutils-gdb/sim/testsuite/cris/c/mremap.c`
Allocator stress test using repeated `malloc`/`realloc` growth and shrink cycles up to multi-megabyte sizes, then a second large allocation. Despite the filename, it tests whatever libc path reaches `mremap`/`mmap2`/`munmap` under the simulator; risk is that it validates high-level allocator success, not syscall-by-syscall semantics.

## `sources/binutils-gdb/sim/testsuite/cris/c/openpf1.c`
Checks `--sysroot` application to `fopen`: it constructs a leading-slash path from `argv[0]`, opens the executable via sysrooted lookup, then confirms `/nonexistent` fails with `ENOENT`. Important assumptions are documented in comments; study note is that sysroot semantics are being tested indirectly through libc path handling.

## `sources/binutils-gdb/sim/testsuite/cris/c/openpf2.c`
Minimal relative-path file-open test under `#sim: --sysroot=$srcdir/$subdir`; it succeeds if `openpf2.c` is readable from the simulator cwd/sysroot. Integration role is validating simulator `chdir` or relative-path rebasing rather than open flags.

## `sources/binutils-gdb/sim/testsuite/cris/c/openpf3.c`
Exercises `rename`, `stat`, and `unlink` on temporary files, with optional path prefixing through `PREFIX`. Important symbol is `err()` for perror+abort; role is basic filesystem mutation coverage, with study interest in verifying both prefixed and unprefixed views resolve consistently.

## `sources/binutils-gdb/sim/testsuite/cris/c/openpf4.c`
Macro wrapper over `openpf3.c` that sets `PREFIX "/"` and enables `--sysroot=$pwd`. Purpose: repeat the same rename/stat/unlink flow for sysrooted absolute paths.

## `sources/binutils-gdb/sim/testsuite/cris/c/openpf5.c`
Stress test for file-descriptor exhaustion: computes `OPEN_MAX`/`_SC_OPEN_MAX`, repeatedly opens its own executable via a leading-slash sysrooted path, and expects eventual `EMFILE` not “too early.” Risk/study note: thresholds allow a few descriptors for stdio/runtime overhead, so it is simulator-resource-policy sensitive.

## `sources/binutils-gdb/sim/testsuite/cris/c/pipe1.c`
Simple leak test: creates and closes `filemax * 10` pipes to ensure descriptors are reclaimed. Role is pipe/open-fd bookkeeping validation; no interprocess semantics are exercised.

## `sources/binutils-gdb/sim/testsuite/cris/c/pipe2.c`
Multi-thread-ish pipe buffer test using `clone` with shared VM/files: child writes one byte, then a large block; parent reads two bytes and closes the read end before `waitpid`. Important symbols are global `pip`, `pipemax`, and `process`; key study point is simulator-specific assumptions about partial large writes and ignored `SIGPIPE`.

## `sources/binutils-gdb/sim/testsuite/cris/c/pipe3.c`
Descriptor-exhaustion test for `pipe()`: loops until creation fails and expects `EMFILE`, again allowing some slack before failure. Integration role is validating simulator TRT/error translation on pipe allocation pressure.

## `sources/binutils-gdb/sim/testsuite/cris/c/pipe4.c`
Corner-case pipe errno test: wrong-end write/read must yield `EBADF`, writing after read-end close with `SIGPIPE` ignored must yield `EPIPE`. Important config is runtime suppression of `SIGPIPE`; role is direct errno semantics checking.

## `sources/binutils-gdb/sim/testsuite/cris/c/pipe5.c`
Simulator-specific oversized-write failure test: allocates `100 * pipemax`, writes it to a pipe with no reader, and expects simulator termination plus `EFBIG` semantics if execution continued. Study note: comments explicitly say this diverges from host/Linux behavior and exists to exercise a simulator-only TRT path.

## `sources/binutils-gdb/sim/testsuite/cris/c/pipe6.c`
Paired large-write scenario with a reader thread: child writes `pipemax * 100` and expects `-1/EFBIG`, parent still reads the first byte and reaps the child. Role is rare-path coverage for partial delivery before oversize rejection; risk is heavy dependence on simulator-internal pipe buffering policy.

## `sources/binutils-gdb/sim/testsuite/cris/c/pipe7.c`
Minimal bad-pointer test for `pipe(NULL)` expecting `-1/EFAULT`. It exists purely to ensure syscall argument validation reaches user space as an errno instead of crashing.

## `sources/binutils-gdb/sim/testsuite/cris/c/readlink1.c`
Checks that `readlink(argv[0], ...)` on a non-symlink executable fails with `EINVAL`. The study note is its explicit dependence on test setup not invoking the program through an actual symlink.

## `sources/binutils-gdb/sim/testsuite/cris/c/readlink10.c`
Bad-buffer test for simulator-provided `/proc/42/exe`: `readlink(..., NULL, 4096)` must fail with `EFAULT`. Role is pure argument-validation coverage.

## `sources/binutils-gdb/sim/testsuite/cris/c/readlink11.c`
Wrapper over `readlink2.c` with quiet-`ENOSYS` and custom `argv0`; purpose is to verify unsupported `readlink` behavior can degrade to user-visible `ENOSYS` without simulator abort. Real logic is inherited from `readlink2.c`.

## `sources/binutils-gdb/sim/testsuite/cris/c/readlink2.c`
Core `/proc/42/exe` test: calls simulator-special `readlink`, accepts `ENOSYS`, else reconstructs the expected executable path from `getcwd` and `argv[0]`, with optional `SYSROOTED` checks. Important symbols are `buf`, `buf2`, and the `SYSROOTED` conditional; risk is path-shape sensitivity and dependence on simulator-synthesized procfs behavior.

## `sources/binutils-gdb/sim/testsuite/cris/c/readlink3.c`
`readlink2.c` variant under `--sysroot=$pwd` with `SYSROOTED` defined. Purpose: confirm procfs path synthesis still matches expected sysroot-trimmed `argv[0]` handling.

## `sources/binutils-gdb/sim/testsuite/cris/c/readlink4.c`
Error-path test for overly long pathnames: builds a massive synthetic path derived from `argv[0]` and expects `readlink` to return `ENAMETOOLONG`. Important symbol `bye()` flushes stderr before abort, indicating debugging friendliness is part of the test design.

## `sources/binutils-gdb/sim/testsuite/cris/c/readlink5.c`
Wrapper over `readlink2.c` with custom `argv0` and expected simulator abort output for unsupported `readlink`. Integration role is validating stop-on-unknown-syscall behavior rather than the success path.

## `sources/binutils-gdb/sim/testsuite/cris/c/readlink6.c`
`readlink2.c` reuse with absolute `argv0`; purpose is to cover a “rare but supported” `argv[0]` form. Study point: visible behavior is still centralized in `readlink2.c`.

## `sources/binutils-gdb/sim/testsuite/cris/c/readlink7.c`
`readlink2.c` reuse with `PWD` unset. Role: ensure path reconstruction does not rely on environment `PWD`.

## `sources/binutils-gdb/sim/testsuite/cris/c/readlink8.c`
Same as `readlink7.c` but under `--sysroot=$pwd` with `SYSROOTED` defined. It combines sysroot and unset-`PWD` path reconstruction cases.

## `sources/binutils-gdb/sim/testsuite/cris/c/readlink9.c`
Short-buffer truncation test for `/proc/42/exe`: uses compile-time macro `X="$pwd"` and expects `readlink` to return exactly `sizeof(buf)` with the prefix bytes copied. Risk/study note: this validates non-null-terminated partial results, not full pathname equality.

## `sources/binutils-gdb/sim/testsuite/cris/c/rename2.c`
Negative `rename` test using `NULL` source and destination pointers; expects `EFAULT`, but linker flags intentionally move `.startup` away from address `0` so lazy simulator memory checks can detect null dereferences. Integration role is ABI/simulator fault-detection coverage.

## `sources/binutils-gdb/sim/testsuite/cris/c/rtsigprocmask1.c`
Threaded unsupported-syscall argument test: creates a pthread, then calls `pthread_sigmask` with an invalid `how` value and expects simulator termination on `rt_sigprocmask`. Study notes are the explicit `-pthread` build flag and the distinction that `pthread_sigmask` returns error codes directly, not via `errno`.

## `sources/binutils-gdb/sim/testsuite/cris/c/rtsigprocmask2.c`
Quiet-`ENOSYS` wrapper around `rtsigprocmask1.c`. Role: confirm the same bad call can surface as `ENOSYS` to user code when simulator policy changes.

## `sources/binutils-gdb/sim/testsuite/cris/c/rtsigsuspend1.c`
Direct `syscall(SYS_rt_sigsuspend, 1, 2)` with expected simulator abort on invalid arguments, or `ENOSYS` if configured. Integration role is argument-decoding coverage for an unsupported signal syscall.

## `sources/binutils-gdb/sim/testsuite/cris/c/rtsigsuspend2.c`
Quiet-`ENOSYS` wrapper over `rtsigsuspend1.c`; behavior is identical except simulator stop output should be suppressed.

## `sources/binutils-gdb/sim/testsuite/cris/c/sched1.c`
Sanity test that `sched_getscheduler(getpid())` reports `SCHED_OTHER`. Role: baseline scheduler policy coverage.

## `sources/binutils-gdb/sim/testsuite/cris/c/sched2.c`
Checks `sched_getparam` fills `sched_priority == 0` for the current process and returns success. Important detail: the struct is pre-filled with `-1` to verify actual writes.

## `sources/binutils-gdb/sim/testsuite/cris/c/sched3.c`
Tests `sched_setscheduler`: `SCHED_OTHER` with priority `0` must succeed, priority `5` must fail with `EINVAL` without mutating the passed struct. Role is scheduler argument validation.

## `sources/binutils-gdb/sim/testsuite/cris/c/sched4.c`
Parallel to `sched3.c` but for `sched_setparam`; success requires priority `0`, failure requires `EINVAL` for `5`. Study note: it checks both return codes and input-struct preservation.

## `sources/binutils-gdb/sim/testsuite/cris/c/sched5.c`
Validates `sched_get_priority_min/max(SCHED_OTHER)` both return `0`. This is a compact ABI expectation test for the simulator’s scheduler model.

## `sources/binutils-gdb/sim/testsuite/cris/c/sched6.c`
Single-call sanity check that `sched_yield()` succeeds. Integration role is minimal syscall availability coverage.

## `sources/binutils-gdb/sim/testsuite/cris/c/sched7.c`
Negative PID test for `sched_getscheduler(99)` expecting `ESRCH`. Role: error-path validation for nonexistent processes.

## `sources/binutils-gdb/sim/testsuite/cris/c/sched8.c`
Negative PID test for `sched_getparam(99, ...)` expecting `ESRCH`. The pre-filled struct again helps detect unintended writes.

## `sources/binutils-gdb/sim/testsuite/cris/c/sched9.c`
Invalid-policy test for `sched_get_priority_min/max(-1)` expecting `EINVAL` on both calls. Simple API contract coverage.

## `sources/binutils-gdb/sim/testsuite/cris/c/seek1.c`
Basic stdio seek test: writes a file, checks `fseek(SEEK_END)`/`ftell`, rewinds, rereads, and compares content. Role is foundational open/write/seek/read coverage.

## `sources/binutils-gdb/sim/testsuite/cris/c/seek2.c`
`seek1.c` rerun under `--sysroot=$pwd/`; purpose is to ensure the same stdio seek flow works with sysrooted paths/cwd.

## `sources/binutils-gdb/sim/testsuite/cris/c/seek3.c`
Regression test for signed `lseek` handling on 64-bit hosts: after reading a known string, `lseek(fd, -30, SEEK_CUR)` must land at offset `36` and expose the substring `"correct"`. Integration role is ABI correctness for negative relative offsets.

## `sources/binutils-gdb/sim/testsuite/cris/c/seek4.c`
Regression test that invalid negative seek from current position returns `-1/EINVAL` and does not corrupt stream position, proven by a subsequent full-file read. Study point: this is a state-preservation test after syscall failure.

## `sources/binutils-gdb/sim/testsuite/cris/c/setrlimit1.c`
Negative resource test: `setrlimit(RLIMIT_NPROC, ...)` should fail with `EINVAL`, indicating the simulator only implements a subset of resources. Role is resource-limit argument coverage.

## `sources/binutils-gdb/sim/testsuite/cris/c/settls1.c`
Direct `set_thread_area` syscall test: low 8 bits must be zero, successful set to `0xcafebe00` must be observable via `pid`/`brp` register reads in inline assembly. Integration role is architecture-specific TLS register plumbing; major study point is the `__arch_v32` split.

## `sources/binutils-gdb/sim/testsuite/cris/c/sig1.c`
Very small signal API smoke test: installs a handler with `signal(SIGFPE, leave)` and exits normally. It checks syscall interpretation, not actual delivery.

## `sources/binutils-gdb/sim/testsuite/cris/c/sig10.c`
Threaded fatal-signal policy test: attempts to ignore `SIGKILL`, starts a pthread, then sends `SIGKILL` to self and expects simulator termination output. Role is multi-thread non-ignorable-signal handling.

## `sources/binutils-gdb/sim/testsuite/cris/c/sig11.c`
Threaded unsupported-signal test: after spawning a pthread, sends signal `77` and expects simulator “Unimplemented signal” termination. Integration role is realtime/nonstandard signal rejection coverage.

## `sources/binutils-gdb/sim/testsuite/cris/c/sig12.c`
Threaded negative `kill` test: sending `SIGBUS` to `getpid()-1` must fail with `ESRCH`, and the spawned thread must still join cleanly. Role is error handling without collateral process damage.

## `sources/binutils-gdb/sim/testsuite/cris/c/sig13.c`
Quiet-`ENOSYS` wrapper over `sig7.c`; verifies unsupported `rt_sigaction` can be surfaced as `ENOSYS` instead of a simulator trap.

## `sources/binutils-gdb/sim/testsuite/cris/c/sig2.c`
Like `sig1.c` but using explicit `sigaction` with `SA_SIGINFO`; it only asserts installation succeeds. Study note: the handler aborts if run, so any unexpected delivery would expose a simulator bug.

## `sources/binutils-gdb/sim/testsuite/cris/c/sig3.c`
Single-thread abort-path test expecting process termination with signal 6. Role is baseline signal/trap reporting.

## `sources/binutils-gdb/sim/testsuite/cris/c/sig4.c`
Multi-thread abort-path test: spawns a busy-yielding pthread then calls `abort()`, expecting simulator output about exiting pid 42 due to signal 6. Integration role is threaded fatal-signal shutdown.

## `sources/binutils-gdb/sim/testsuite/cris/c/sig5.c`
Single-thread uncaught `SIGBUS` test via `kill(getpid(), SIGBUS)` expecting “Unimplemented signal: 7” termination. It probes simulator signal delivery gaps.

## `sources/binutils-gdb/sim/testsuite/cris/c/sig6.c`
Threaded counterpart to `sig5.c`; same uncaught `SIGBUS`, but with extra expected “Exiting pid 42” output. Role is multi-thread signal fanout/termination policy coverage.

## `sources/binutils-gdb/sim/testsuite/cris/c/sig7.c`
Unsupported `sigaction` case: configures a `SA_SIGINFO` action, calls `sigaction(SIGFPE, ...)`, and expects simulator abort or `ENOSYS`. Study note: this is specifically about `rt_sigaction`, not generic signal delivery.

## `sources/binutils-gdb/sim/testsuite/cris/c/sig8.c`
Single-thread ignored-signal test: sets `SIGALRM` to `SIG_IGN`, raises it, and still expects simulator termination because single-thread signal support is intentionally incomplete. Role is documenting simulator limitation.

## `sources/binutils-gdb/sim/testsuite/cris/c/sig9.c`
Threaded ignored-signal success case: with `SIGALRM` ignored, a spawned thread joins successfully after the signal is sent. This contrasts with `sig8.c` and marks the supported multi-thread path.

## `sources/binutils-gdb/sim/testsuite/cris/c/sigreturn1.c`
Direct spurious `sigreturn` syscall with dummy args; expects simulator abort or `ENOSYS`. Role is validating no fake signal-handler frame is accepted.

## `sources/binutils-gdb/sim/testsuite/cris/c/sigreturn2.c`
Threaded version of `sigreturn1.c`: creates a pthread before issuing the bogus syscall. Study note: behavior should remain “invalid sigreturn,” confirming no thread-specific relaxation.

## `sources/binutils-gdb/sim/testsuite/cris/c/sigreturn3.c`
Quiet-`ENOSYS` wrapper over `sigreturn1.c`. Purpose: same invalid call, different unknown-syscall policy.

## `sources/binutils-gdb/sim/testsuite/cris/c/sigreturn4.c`
Quiet-`ENOSYS` threaded wrapper over `sigreturn2.c`. Role: combine multi-thread and quiet-policy coverage.

## `sources/binutils-gdb/sim/testsuite/cris/c/sjlj.c`
Tests machine support for `setjmp`/`longjmp`: `setjmp` stores context, `f()` performs `longjmp(b, 42)`, and the program prints `pass` only if control and value are restored correctly. Role is low-level register/stack preservation coverage.

## `sources/binutils-gdb/sim/testsuite/cris/c/sock1.c`
Socket syscall stub test: `socket(PF_INET, SOCK_STREAM, IPPROTO_TCP)` must fail with `ENOSYS`. Study point: it validates clean stubbing, not networking.

## `sources/binutils-gdb/sim/testsuite/cris/c/stat1.c`
Basic `stat(".")` test ensuring the current directory reports `S_ISDIR`. Role is foundational filesystem metadata coverage.

## `sources/binutils-gdb/sim/testsuite/cris/c/stat2.c`
Basic `lstat(".")` variant of `stat1.c`; confirms directory metadata is available through the symlink-aware entry point too.

## `sources/binutils-gdb/sim/testsuite/cris/c/stat3.c`
Sysrooted `stat` test: verifies `"."` is a directory and `"/Makefile"` resolves to a regular file under `--sysroot=$pwd`. Integration role is absolute-path rebasing validation.

## `sources/binutils-gdb/sim/testsuite/cris/c/stat4.c`
Sysrooted `lstat` test on `"/" + argv[0]`; purpose is to confirm the executable is reachable as a regular file through absolute sysrooted lookup. Risk: relies on `argv[0]` shape.

## `sources/binutils-gdb/sim/testsuite/cris/c/stat5.c`
Negative `lstat("nonexistent")` test expecting `ENOENT`. Pure errno coverage.

## `sources/binutils-gdb/sim/testsuite/cris/c/stat7.c`
Bad-pointer test for `lstat(NULL, &buf)` allowing either `EINVAL` or `EFAULT` because simulator and Linux differ. Study note: the test intentionally accepts both behaviors.

## `sources/binutils-gdb/sim/testsuite/cris/c/stat8.c`
Direct `syscall(SYS_lstat64, ".", NULL)` bad-buffer test, again accepting `EINVAL` or `EFAULT`; it bypasses glibc, which would segfault first. Role is raw syscall ABI validation.

## `sources/binutils-gdb/sim/testsuite/cris/c/syscall1.c`
Unknown-syscall stop test using CRIS gap number `166`; expects simulator diagnostic with argument dump. Role is central policy test for unsupported syscalls.

## `sources/binutils-gdb/sim/testsuite/cris/c/syscall2.c`
Same as `syscall1.c` but for syscall number `0`, a special case with a different argument order/output expectation. Study point: it verifies argument capture for edge-number dispatch.

## `sources/binutils-gdb/sim/testsuite/cris/c/syscall3.c`
Explicit `--cris-unknown-syscall=stop` wrapper over `syscall1.c`; it restates the default policy and ensures configuration parsing does not change semantics.

## `sources/binutils-gdb/sim/testsuite/cris/c/syscall4.c`
`syscall2.c` counterpart to `syscall3.c`; same goal for syscall number `0`.

## `sources/binutils-gdb/sim/testsuite/cris/c/syscall5.c`
`syscall1.c` under `--cris-unknown-syscall=enosys`; simulator should print the diagnostic, return `ENOSYS`, and let user code continue. Role is mixed-report/continue policy coverage.

## `sources/binutils-gdb/sim/testsuite/cris/c/syscall6.c`
`syscall2.c` under `--cris-unknown-syscall=enosys`; same policy check for the number-0 special case.

## `sources/binutils-gdb/sim/testsuite/cris/c/syscall7.c`
Quiet-`ENOSYS` wrapper over `syscall1.c`; diagnostic should disappear while user code still prints `ENOSYS`/`xyzzy`.

## `sources/binutils-gdb/sim/testsuite/cris/c/syscall8.c`
Quiet-`ENOSYS` wrapper over `syscall2.c`; same policy, number-0 path.

## `sources/binutils-gdb/sim/testsuite/cris/c/sysctl1.c`
Direct `_sysctl` syscall test with a plausible `name` vector and invalid `oldval=(void*)-1`, expecting `EFAULT`. Important symbol is the locally redefined `__sysctl_args`; role is raw-ABI coverage without depending on missing headers.

## `sources/binutils-gdb/sim/testsuite/cris/c/sysctl2.c`
Unsupported `_sysctl` test using `name={99,99}` and expecting simulator “Unimplemented _sysctl syscall” output or `ENOSYS`. Study point: unlike `sysctl1.c`, the failure is semantic, not bad-pointer validation.

## `sources/binutils-gdb/sim/testsuite/cris/c/sysctl3.c`
Quiet-`ENOSYS` wrapper over `sysctl2.c`; same unsupported-call path with suppressed simulator diagnostics.

## `sources/binutils-gdb/sim/testsuite/cris/c/thread2.c`
Pthread scheduler-parameter sanity test: `pthread_getschedparam` must return `SCHED_OTHER`/priority `0`, and `pthread_setschedparam` with the same values must succeed. Role is high-level pthread-to-scheduler integration coverage.

## `sources/binutils-gdb/sim/testsuite/cris/c/thread3.c`
Simple multi-thread yield test: two worker threads each call `sched_yield()` repeatedly and must join successfully. Study note: it validates cooperative thread switching, not data races or locking.

## `sources/binutils-gdb/sim/testsuite/cris/c/thread4.c`
Pthread cancellation corner case: worker enables cancellation, writes progress bytes to stderr around `pthread_testcancel`, main yields a few times, cancels, joins, and prints `" ok"`. Integration role is cancellation delivery and cleanup semantics; output is deliberately somewhat libc-version-sensitive.

## `sources/binutils-gdb/sim/testsuite/cris/c/thread5.c`
Signal/pthread mask interaction test: a worker prints `"abbb"`, main installs `SIGUSR1`, blocks it, self-sends it with `pthread_kill`, later unblocks and requires handler `sigusr1` to run only after `ok` is set. Important globals are `ok` and volatile `done`; role is deferred signal delivery across pthread masks.

## `sources/binutils-gdb/sim/testsuite/cris/c/time1.c`
Simulator-time progression test: repeated `gettimeofday` calls must advance by exactly 1000 microseconds per syscall, and `time(NULL)` must match the last `tv_sec`. This is intentionally simulator-specific and would not hold on real hosts.

## `sources/binutils-gdb/sim/testsuite/cris/c/time2.c`
Checks Linux `time()` semantics through libc: `time(&x)` must both return and store the same non-`-1` value. Role is argument-writeback validation.

## `sources/binutils-gdb/sim/testsuite/cris/c/truncate1.c`
Basic `truncate` test: creates a file, shortens it by 10 bytes, rereads, and verifies length and prefix contents. Role is filesystem mutation plus metadata-length behavior.

## `sources/binutils-gdb/sim/testsuite/cris/c/truncate2.c`
Sysrooted wrapper over `truncate1.c` with `PREFIX "/"`. Purpose: repeat the same truncate flow using absolute sysrooted paths.

## `sources/binutils-gdb/sim/testsuite/cris/c/ugetrlimit1.c`
Negative resource test for `getrlimit(RLIMIT_NPROC, ...)` expecting `EINVAL`. Integration role mirrors `setrlimit1.c` for read-side behavior.

## `sources/binutils-gdb/sim/testsuite/cris/c/uname1.c`
Checks `uname().machine` matches `"cris"` or `"crisv32"` depending on `__arch_v32`. Role is architecture-identity ABI coverage; risk is missing `<string.h>` include in the visible file, though many toolchains still compile it.

## `sources/binutils-gdb/sim/testsuite/cris/c/writev1.c`
Straightforward `writev` smoke test: writes five iovecs to fd 1 and expects total byte count `15` plus `"pass"`. Important symbol is macro `X(x)` for static iovec construction.

## `sources/binutils-gdb/sim/testsuite/cris/c/writev2.c`
Negative `writev` test using fd `99`; it accepts either `EBADF` or simulator-specific `EINVAL`. Study note: the comment documents known divergence from host/Linux.

## `sources/binutils-gdb/sim/testsuite/cris/hw/rv-n-cris/quit.s`
Minimal CRIS hardware-simulator program using `testutils.inc` macros `startnostack` and `quit`. Role is a bare exit-path sanity check for the rv-n-cris target.

## `sources/binutils-gdb/sim/testsuite/cris/hw/rv-n-cris/testutils.inc`
CRIS assembly helper include extending `../../asm/testutils.inc`; key content is macro `singlevec` that emits a full exception vector table with one selected entry and configurable alignment. Integration role is ABI-relevant exception-table construction for simulator tests; study point is the V32 vs earlier alignment comment.

## `sources/binutils-gdb/sim/testsuite/d10v/exit47.s`
Minimal D10V operating-environment test: starts via `t-macros.i` and exits with status 47. Role is harness verification for exit status handling.

## `sources/binutils-gdb/sim/testsuite/d10v/hello.s`
Tiny D10V hello-world using macros `hello` and `exit0`. Purpose is stdout path and startup macro validation.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-ld-d.s`
Alignment-exception test for direct `ld`: sets DMAP to instruction memory, installs an interrupt check for `VEC_AE`, performs aligned then misaligned loads at `0x4000`/`0x4001`, and expects control transfer to `test_ld`. Role is exception-vector correctness for misaligned direct loads.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-ld-i.s`
Same alignment-exception idea as `t-ae-ld-d.s`, but using register-indirect `ld @r10`. Study note: it specifically checks the indirect addressing form.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-ld-id.s`
Alignment-exception test for indexed-displacement `ld @(disp,r10)`, using offsets that make the second access unaligned. Role: decoder/executor coverage for displaced loads.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-ld-im.s`
Alignment-exception test for post-decrement load form `ld @r10-`. Important point is that address update semantics and exception detection must both be right.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-ld-ip.s`
Alignment-exception test for post-increment `ld @r10+`. Role mirrors the other `ld` variants with auto-increment side effects.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-ld2w-d.s`
Alignment-exception test for direct doubleword load `ld2w @imm`. Study note: it probes 32-bit access alignment rather than 16-bit load alignment.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-ld2w-i.s`
`ld2w` register-indirect alignment test. Same integration role as the direct variant, different addressing mode.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-ld2w-id.s`
Indexed/displacement `ld2w` alignment test. It exists to ensure offset decoding still triggers the correct exception vector.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-ld2w-im.s`
Post-decrement `ld2w` alignment test. Important for verifying address update and exception ordering.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-ld2w-ip.s`
Post-increment `ld2w` alignment test. Together with the other `ld2w` files, it covers the misaligned-access matrix.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-st-d.s`
Direct-store alignment-exception test for `st @imm`. Role is write-side counterpart to `t-ae-ld-d.s`.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-st-i.s`
Register-indirect store alignment test. It validates misaligned write exceptions for `st @r10`.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-st-id.s`
Displacement-addressed store alignment test. Purpose: ensure indexed store forms trap correctly.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-st-im.s`
Post-decrement store alignment test. Study note: auto-update behavior must not mask the misalignment exception.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-st-ip.s`
Post-increment store alignment test. Another addressing-mode-specific exception probe.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-st-is.s`
Stack-predecrement store alignment test using `SP`. Role is special-register addressing coverage for misaligned stores.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-st2w-d.s`
Direct doubleword store alignment test. It checks wide-store exception behavior.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-st2w-i.s`
Register-indirect `st2w` alignment test. Same idea, different addressing form.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-st2w-id.s`
Displacement `st2w` alignment test. Helps cover decoder/executor combinations for wide stores.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-st2w-im.s`
Post-decrement `st2w` alignment test. Important because auto-update interacts with exception timing.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-st2w-ip.s`
Post-increment `st2w` alignment test. Role: complete the wide-store addressing matrix.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-st2w-is.s`
Stack-predecrement `st2w` alignment test via `SP`. Study note: stack auto-update and 32-bit alignment are both under test.

## `sources/binutils-gdb/sim/testsuite/d10v/t-dbt.s`
Tests D10V debug-trap handling: rewrites the DBT vector in mapped instruction memory to jump to `success`, executes `dbt`, then checks `PSW` bits. Important integration piece is self-patching the vector table through DMAP/IMAP.

## `sources/binutils-gdb/sim/testsuite/d10v/t-ld-st.s`
Basic D10V load/store functional test covering `ld`, `st`, `ld2w`, and `st2w` against labeled data. Role is non-exceptional memory-access correctness.

## `sources/binutils-gdb/sim/testsuite/d10v/t-mac.s`
Accumulator arithmetic test for `MACU` and `MACSU` under different `FX` modes, using helper macros like `loadacc2` and `checkacc2`. Integration role is DSP-style multiply-accumulate semantics and saturation behavior.

## `sources/binutils-gdb/sim/testsuite/d10v/t-mod-ld-pre.s`
Large modulo-addressing test: toggles modulo mode in `PSW`, programs `MOD_E`/`MOD_S`, and checks wraparound behavior for `ld` and `ld2W` with increment/decrement, then reruns with modulo disabled. Study note: this is one of the more architecture-semantic-heavy D10V tests.

## `sources/binutils-gdb/sim/testsuite/d10v/t-msbu.s`
Tests `MSBU` accumulator instruction with `FX` clear and set, verifying accumulator contents after signed/unsigned mixed subtraction-multiply behavior. Role is DSP arithmetic correctness.

## `sources/binutils-gdb/sim/testsuite/d10v/t-mulxu.s`
Tests `MULXU` under both `FX` modes, checking accumulator result halves. Purpose: wide multiply semantics and saturation/extension rules.

## `sources/binutils-gdb/sim/testsuite/d10v/t-mvtac.s`
Covers accumulator move instructions `mvtaclo`, `mvtacg`, and `mvtachi`, plus direct accumulator loading via `loadacc2`. Role is register-transfer correctness for accumulator subfields.

## `sources/binutils-gdb/sim/testsuite/d10v/t-mvtc.s`
Extensive control-register test: writes/reads `PSW`, `BPSW`, `DPSW`, `MOD_E`, and `MOD_S`, checking writable vs hardwired-zero bits. Important symbols are many `PSW_*` constants from `t-macros.i`; study note is that this is a strong ABI-definition test for special registers.

## `sources/binutils-gdb/sim/testsuite/d10v/t-rac.s`
Tests `RAC` with accumulator `a0`, confirming both result extraction and `PSW` flag updates. Role is accumulator-to-register rounding/shift behavior.

## `sources/binutils-gdb/sim/testsuite/d10v/t-rachi.s`
Checks `rachi` across positive, negative, and rounding-sensitive accumulator states. Study note: this isolates high-half extraction semantics.

## `sources/binutils-gdb/sim/testsuite/d10v/t-rdt.s`
Trap return test for `RTD`: preloads `dpc` and `dpsw`, executes `RTD`, and expects control transfer plus restored `PSW` bits. Role is exception-return ABI validation.

## `sources/binutils-gdb/sim/testsuite/d10v/t-rep.s`
Tests `rep` loop semantics in two ways: reaching the endpoint via a branch and executing the body the exact requested number of times. Role is repeat-loop control-flow correctness.

## `sources/binutils-gdb/sim/testsuite/d10v/t-rie-xx.s`
Injects raw opcode words representing an example reserved/illegal instruction and verifies `VEC_RIE` handling through the interrupt check macro. Purpose: decoder fault path coverage.

## `sources/binutils-gdb/sim/testsuite/d10v/t-rte.s`
Interrupt return test for `RTE`: preloads `bpc`/`bpsw`, executes `RTE`, and checks restored `PSW`. Role mirrors `t-rdt.s` for a different return path.

## `sources/binutils-gdb/sim/testsuite/d10v/t-sac.s`
Tests `sac` accumulator-to-register transfer, including saturation behavior into two registers (`r4`, `r5`). Study point: it validates both result halves, not just one register.

## `sources/binutils-gdb/sim/testsuite/d10v/t-sachi.s`
Simpler `sachi` tests for saturated high-part extraction from accumulators. Role is a narrow functional complement to `t-sac.s`.

## `sources/binutils-gdb/sim/testsuite/d10v/t-sadd.s`
Accumulator saturated-add test under `PSW_FX|PSW_ST|PSW_SM`, covering normal addition, overflow, and underflow. Important here is that source and destination accumulators are both checked after each op.

## `sources/binutils-gdb/sim/testsuite/d10v/t-slae.s`
Tests `slae` left/right shifting of accumulators with and without saturation mode and with negative shift counts. Role is combined shift-direction and saturation semantics.

## `sources/binutils-gdb/sim/testsuite/d10v/t-sp.s`
Checks split stack-pointer banks by writing `sp` in supervisor/user modes (`PSW_SM`) and reading the distinct values back. Role is special-register bank switching correctness.

## `sources/binutils-gdb/sim/testsuite/d10v/t-sub.s`
Macro-driven integer subtraction test over several 16-bit operand pairs, explicitly checking both result and carry. Study point: comments note D10V implements subtraction as negated addition.

## `sources/binutils-gdb/sim/testsuite/d10v/t-sub2w.s`
Wide (`SUB2W`) subtraction variant checking 32-bit result pairs and carry. Role is long-word arithmetic flag correctness.

## `sources/binutils-gdb/sim/testsuite/d10v/t-subi.s`
Immediate subtraction test for `SUBI`, again verifying result and carry for representative cases. Integration role is immediate-decoder plus arithmetic semantics.

## `sources/binutils-gdb/sim/testsuite/d10v/t-trap.s`
Minimal D10V trap/exit test that simply exits with status 47 in operating environment. Purpose is harness sanity for trap-based exit.

## `sources/binutils-gdb/sim/testsuite/example-synacor/add.s`
Synacor example ISA test for `ADD`, using `EQ`/`JF` checks and `pass` macro. It covers immediate-immediate, register-register, and modular negative-value encoding (`0x7ffe` as `-2`).

## `sources/binutils-gdb/sim/testsuite/example-synacor/and.s`
Small `AND` instruction test with immediate operands then a register reuse. Role is basic ALU semantics for the example architecture.

## `sources/binutils-gdb/sim/testsuite/example-synacor/call.s`
Tests `CALL` by invoking address `3`, then `POP`ping the saved return address and checking it equals `2`. Integration role is call-stack/PC-save behavior.

## `sources/binutils-gdb/sim/testsuite/example-synacor/exit-0.s`
Minimal no-op program that simply reaches `pass`. Purpose is “simulator stays alive and starts correctly,” not instruction semantics depth.

## `sources/binutils-gdb/sim/testsuite/example-synacor/gt.s`
Tests `GT` with immediates and registers across greater/equal/less cases. Role is boolean result semantics for comparisons.

## `sources/binutils-gdb/sim/testsuite/example-synacor/isa.inc`
Core macro definition file for the fake Synacor-like ISA: defines registers `r0..r7`, little-endian word emitter `_op`, and one macro per opcode. Integration role is binary-tooling relevant because it fixes encoding layout and immediate/register number space.

## `sources/binutils-gdb/sim/testsuite/example-synacor/jmp.s`
One-instruction `JMP` test that skips a `HALT` and reaches `pass`. Role is direct control-flow validation.

## `sources/binutils-gdb/sim/testsuite/example-synacor/mem.s`
Tests `RMEM` and `WMEM`: reads instruction memory, patches the first `JMP` target, rereads through a register address, then jumps back to confirm self-modifying memory works. Study note: this file is a good entry point for understanding the example architecture’s unified memory model.

## `sources/binutils-gdb/sim/testsuite/example-synacor/mod.s`
Simple `MOD` instruction test with immediate and register-fed forms. Role is arithmetic remainder semantics.

## `sources/binutils-gdb/sim/testsuite/example-synacor/mult.s`
Tests `MULT` with two small cases, one using the previous result as input. Purpose: multiplication semantics.

## `sources/binutils-gdb/sim/testsuite/example-synacor/not.s`
Checks `NOT` on a register holding `0xc`, expecting 15-bit inversion result `0x7ff3`. Study note: expected width is encoded in the golden value.

## `sources/binutils-gdb/sim/testsuite/example-synacor/or.s`
Small `OR` instruction test using immediates and then a register self-or. Role is bitwise OR correctness.

## `sources/binutils-gdb/sim/testsuite/example-synacor/push-pop.s`
Stack semantics test: pushes an immediate and a register value, pops in reverse order, and checks all values. Integration role is basic stack discipline validation.

## `sources/binutils-gdb/sim/testsuite/example-synacor/ret.s`
Tests `RET` by manually pushing return address `2`, executing `RET`, and reaching `pass`. Role: stack-based return control flow.

## `sources/binutils-gdb/sim/testsuite/example-synacor/set.s`
Tests `SET` for immediate-to-register and register-to-register moves. Role is the simplest register write semantics.

## `sources/binutils-gdb/sim/testsuite/example-synacor/testutils.inc`
Harness macros for the example ISA: includes `isa.inc`, defines `pass`/`fail` output sequences via repeated `OUT`, and declares `_start`. Binary-tooling relevance is high because all tests depend on this macro layer to encode startup and verdict behavior.

## `sources/binutils-gdb/sim/testsuite/frv/testutils.inc`
Large FR-V harness macro library: initializes caches, registers, stack, TBR, and defines extensive helpers for GR/FR/SPR/accumulator setup, assertions, constants, and pass/fail syscalls. Integration role is foundational ABI scaffolding for FR-V assembler tests; study it as the execution contract rather than as a single testcase.

## `sources/binutils-gdb/sim/testsuite/ft32/basic.s`
Comprehensive FT32 ISA regression covering constants, memory loads/stores, stack ops, shifts/rotates, branches/calls, bitfield ops, literals, comparisons, recursive calls, string/memory builtins, atomic exchange, and PM write-port behavior. Important dependencies are `EXPECT`/`PASS` from `testutils.inc`; this is the central study file for FT32 semantics, with many architecture-specific corner cases embedded.

## `sources/binutils-gdb/sim/testsuite/ft32/testutils.inc`
FT32 harness macros: `outch`, `exit`, `start`, `PASS`, and `EXPECT`, plus helper routine `loadcc` and `failcase`. Integration role is simulator I/O/exit ABI definition, especially the magic MMIO addresses `0x10000` and `0x1fffc`.

## `sources/binutils-gdb/sim/testsuite/h8300/addb.s`
Very broad H8 `add.b` conformance test across immediate, register, indirect, auto-inc/dec, displacement, and absolute modes, with CPU-family conditionals and explicit opcode comments. It depends heavily on `testutils.inc` macros like `set_grs_a5a5` and flag testers; study note: it is both semantic and encoding coverage, and some cases are `h8sx`-only.

## `sources/binutils-gdb/sim/testsuite/h8300/addl.s`
Large H8 `add.l` matrix covering immediate/register/memory source and destination combinations, including 2/16/32-bit displacements and abs16/abs32 forms. Integration role is one of the main longword arithmetic-plus-addressing conformance suites; risk is complexity, but the inline opcode comments make it valuable for decoder study.

## `sources/binutils-gdb/sim/testsuite/h8300/adds.s`
Focused test for `adds #1/#2/#4, erd`, verifying result and that condition codes remain unchanged. Role is narrow instruction-semantics coverage for 32-bit-only CPUs.

## `sources/binutils-gdb/sim/testsuite/h8300/addw.s`
Word-sized add tests for immediate and register forms, with the 3-bit immediate case gated to `h8sx`. Role is mid-width ALU coverage with CPU-family feature checks.

## `sources/binutils-gdb/sim/testsuite/h8300/addx.s`
Extensive `addx` test suite across byte/word/long widths, carry-in zero/one cases, register and memory forms, and multiple addressing modes. Important study point: it couples arithmetic results to carry/zero/negative/overflow expectations and is a strong reference for carry-propagating addition semantics.

## `sources/binutils-gdb/sim/testsuite/h8300/andb.s`
Broad `and.b` suite plus `andc` coverage for `ccr`/`exr`, spanning register and several memory-addressing forms with CPU gating. Role is bitwise-AND semantics plus condition-code/control-register manipulation.

## `sources/binutils-gdb/sim/testsuite/h8300/andl.s`
Longword `and.l` test for immediate16/immediate32/register forms, with `h8sx` gating for the 16-bit immediate variant. Purpose: verify 32-bit bitwise semantics and feature availability.

## `sources/binutils-gdb/sim/testsuite/h8300/andw.s`
Word-sized `and.w` tests for immediate and register operands. Role is straightforward bitwise ALU coverage.

## `sources/binutils-gdb/sim/testsuite/h8300/band.s`
Bit-operation suite covering `band`, `bor`, `bxor`, `bld`, `bst`, `bstz`, and `btst` on registers, indirect memory, and absolute addresses with family-specific availability. Integration role is condition-code-centric bit manipulation semantics; study note: many assertions care only about carry/zero behavior, not register mutation.

## `sources/binutils-gdb/sim/testsuite/h8300/bfld.s`
`h8sx`-only bitfield load/store test for `bfld` and `bfst`, extracting or depositing masked bit groups between memory and 8-bit registers. Good study file for multi-bit bitfield semantics and raw opcode fallback comments.

## `sources/binutils-gdb/sim/testsuite/h8300/biand.s`
Complementary bit-immediate suite for inverted forms `biand`, `bior`, `bixor`, `bild`, `bist`, `bistz`, plus `bnot`, across registers and memory. Role is to distinguish inverted-bit semantics from the non-inverted variants in `band.s`.

## `sources/binutils-gdb/sim/testsuite/h8300/bra.s`
Branch instruction test spanning displacement forms and, on `h8sx`, register-target branches plus `bra/s` delay-slot behavior. Important study point is that it validates not just destination control flow but whether delay-slot instructions execute exactly once.

## `sources/binutils-gdb/sim/testsuite/h8300/brabc.s`
`h8sx`-only branch-on-bit-clear/set tests (`bra/bc`, `bra/bs`) using indirect and absolute memory operands with 8- or 16-bit branch displacements. Role is bit-test-driven control flow coverage.

## `sources/binutils-gdb/sim/testsuite/h8300/bset.s`
Large `bset`/`bclr` suite for immediate and register bit indices on registers and memory, plus `bset/eq`, `bclr/eq`, `bset/ne`, and `bclr/ne` on `h8sx`. It is a key study file for bit-write instructions, conditional execution based on flags, and CPU-family feature splits.
