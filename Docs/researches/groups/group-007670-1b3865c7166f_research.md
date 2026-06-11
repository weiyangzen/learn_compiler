## `sources/systemtap/testsuite/systemtap.language_server/stap_language_server_tester.py`
Black-box Python `unittest` harness for `stap --language-server`. `Method` centralizes LSP method strings; `MockClient` owns JSON-RPC startup, `initialize`/`initialized`, fake document lifecycle, and full vs incremental completion requests; `ServerCompletionTests` and `ServerIntegrationTests` validate completion labels, sync semantics, shutdown/error behavior, and advertised server capabilities. Dependencies are `jsonrpc`, `subprocess`, env `TEST_PATH`/`TEST_C_FILE`, and an external `stap` binary; main risks are destructor-driven shutdown, hard-coded protocol/server metadata, filesystem-dependent completion cases, and assumptions about host paths and environment patching.

## `sources/systemtap/testsuite/systemtap.pass1-4/debugtypes.cxx`
Minimal C++ binary for debug-type coverage: two structs (`s1`, `s2`) hold the same fields in opposite order to force distinct layout/debug info, globals `S1`/`S2` ensure materialization, and `func1`/`func2` read member `i` through typed pointers. Integration role is likely pass1-4/type-debug tests rather than runtime logic. Study the ABI angle: field order changes padding/alignment, so this is useful for checking DWARF/type decoding rather than computation correctness.

## `sources/systemtap/testsuite/systemtap.printf/memory1_module.c`
Kernel test module exposing stable string read/write helpers for SystemTap memory-format tests. Key symbols are exported `stp_memory1_set_str`/`stp_memory1_get_str`, `/proc` entry `stap_memory1_test`, and version-gated `proc_ops` vs `file_operations`; `asm("")` plus `noinline` try to preserve probeable call sites. Dependencies are kernel APIs (`proc_fs`, `copy_{from,to}_user`, `EXPORT_SYMBOL`); risks are fixed-size buffers, no explicit bounds check beyond truncation, and tight kernel-version coupling.

## `sources/systemtap/testsuite/systemtap.printf/pretty-bits.h`
Defines `struct pretty_bits` with signed/unsigned 4-bit bitfields over `char` and `int`. Purpose is ABI-sensitive pretty-print coverage for bitfield decoding and sign-extension. Study notes: layout, packing, and signedness are compiler/ABI sensitive, so this header is mainly valuable as probe data shape, not portable application logic.

## `sources/systemtap/testsuite/systemtap.printf/pretty-char.h`
Tiny header defining `struct pretty_chars { char a, b, c, d, e; };`. It exists as simple pretty-printer input for contiguous scalar fields. Risk is low; study it as the control case against more complex layouts like bitfields or padded structs.

## `sources/systemtap/testsuite/systemtap.printf/print_user_buffer.c`
Simple userspace producer for buffer-printing tests: writes `"foobar\n"` and then a two-byte buffer containing NUL plus newline to stdout. The interesting part is the second write, which exercises handling of embedded NULs in user buffers. Dependencies are only `write(2)`/`unistd.h`; integration role is deterministic probe input rather than business logic.

## `sources/systemtap/testsuite/systemtap.python/celsius.py`
Small Python script for Python-probe coverage. `celsius_to_farenheit` intentionally allocates tuple/list/set/dict locals before returning a string conversion, giving the tracer diverse local objects plus global `aglobal9`; `main` handles argv parsing and prints a formatted line. Risks/study: misspelled “farenheit” is preserved in identifiers/output, and the script is designed for inspectable runtime state more than robust CLI behavior.

## `sources/systemtap/testsuite/systemtap.python/class.py`
Python class/object-state test. `Account` exposes constructor, `deposit`, `withdrawal`, and `inquiry`; the `__main__` block mutates two instances and prints balances, giving probes class instances, bound methods, and attribute updates. Integration role is runtime object inspection; risk is minimal, but note the script uses straightforward mutable state rather than error-checked financial semantics.

## `sources/systemtap/testsuite/systemtap.python/python-var.py`
Coverage script that instantiates many Python value categories for variable-introspection tests. It defines `ret0`, class `xqueue`, numerous globals (`g_none`, `g_type`, `g_bool`, numeric/string/container/callable objects, `zip`, file handle, `Ellipsis`), and mirrors most of them as locals in `main`, with Python-2-only `xrange` branches. Study notes: version-gated behavior is the point here, so object repertoire matters more than control flow; probe consumers must tolerate Python 2/3 differences.

## `sources/systemtap/testsuite/systemtap.speculate/speculate.c`
Tiny C workload for speculative tracing tests. It opens “good” and “bad” files, performs a known sequence of `write` calls, and finally writes `BOGUS` (`NULL`) to trigger a failing case. Integration role is to drive `spec_example.stp` with predictable good/bad paths; risk is deliberate fault injection and leftover temp files under `/tmp`.

## `sources/systemtap/testsuite/systemtap.syscall/accept.c`
Syscall coverage driver for `accept`, with comments acknowledging libc may route to `accept4`. It creates invalid-FD, non-socket, and malformed-argument cases around an `AF_INET` socket plus `/dev/null`, and the `//staptest//` regexes encode expected argument pretty-printing and errno mapping. Study notes: portable behavior depends on libc substitution and architecture-specific formatting, which is why patterns allow both `accept` and `accept4`.

## `sources/systemtap/testsuite/systemtap.syscall/accept4.c`
`accept4`-specific counterpart gated by `__GLIBC_PREREQ(2, 10)`. It tests bad fd/socket cases, bogus sockaddr pointers, and flag rendering including `SOCK_CLOEXEC` and an all-bits-set invalid flags case. Integration role is syscall tapset coverage; main risk is glibc/kernel feature mismatch and architecture-dependent availability of `accept4`.

## `sources/systemtap/testsuite/systemtap.syscall/access.c`
Exercises `access` and, when supported, `faccessat`, with feature-macro-based `GLIBC_SUPPORT`. It creates a file and probes all common mode combinations plus invalid pathname/mode/dirfd cases, while the staptest patterns explicitly allow libc to implement `access` through `faccessat` or newer `faccessat2`. Study notes: this file is mostly about wrapper/syscall resolution and flag-string correctness across libc generations.

## `sources/systemtap/testsuite/systemtap.syscall/acct.c`
Minimal `acct(2)` coverage: locks memory with `mlockall`, calls `acct("foobar")`, then an invalid pointer variant. The role is validating syscall argument capture, especially pathname pretty-printing and fault handling. Risks are limited, though accounting syscalls are permission-sensitive and intentionally expected to fail.

## `sources/systemtap/testsuite/systemtap.syscall/adjtimex.c`
Covers `adjtimex` and its raw-syscall behavior on bad pointers. It initializes a `struct timex` with `ADJ_STATUS` so the formatter can display decoded fields, then uses `syscall(__NR_adjtimex, (struct timex *)-1)` because the glibc wrapper would segfault. Study notes: good example of the suite bypassing libc when wrappers sanitize or crash before the kernel sees test inputs.

## `sources/systemtap/testsuite/systemtap.syscall/aio.c`
Direct Linux AIO ABI exerciser using `io_setup`, `io_submit`, `io_getevents`, `io_cancel`, and `io_destroy` via custom syscall wrappers. It includes one nominal async write path, then a broad matrix of invalid handles, counts, and pointers, with 32/64-bit-sensitive expected output. Integration role is syscall pretty-print coverage for legacy Linux AIO structures; risk is dependence on `linux/aio_abi.h` and kernel support.

## `sources/systemtap/testsuite/systemtap.syscall/alarm.c`
Tests `alarm`, `pause`, `sleep`, `usleep`, and `nanosleep`, with architecture-specific expectations where libc uses `setitimer` or `rt_sigsuspend`. It installs a SIGALRM handler, exercises cancel/reset cases, and documents inputs that would segfault wrapper code. Study notes: this file is mostly about syscall aliasing and time-value formatting rather than timer logic.

## `sources/systemtap/testsuite/systemtap.syscall/arch_prctl.c`
x86/x86_64-only coverage for deprecated `arch_prctl`. It defines its own macro wrapper, tests `ARCH_GET_FS`, invalid codes, and both pointer/value forms of the second argument to stress arg decoding. Integration role is ABI-specific syscall coverage; main study point is that the same numeric field can represent either an address or value depending on command.

## `sources/systemtap/testsuite/systemtap.syscall/arg_write/dir.c`
Specialized mutation test for pathname-argument capture on directory syscalls. Helper wrappers intentionally write `"STAPTEST"` into global buffer `s` and pass shifted pointers/adjusted args (`s-1`, `s+1`, `fd-1`, `mode-1`) so the traced syscall sees a valid final value even though the C call site argument literal is different. Integration role is verifying “argument-at-syscall-time” capture, not source-level parameters; risk is the intentionally tricky pointer arithmetic.

## `sources/systemtap/testsuite/systemtap.syscall/arg_write/poll.c`
Similar to `arg_write/dir.c`, but for epoll/poll APIs. Wrapper helpers perturb fd, pointer, timeout, and signal-mask arguments before the syscall boundary, and the expected stap output reflects the post-adjustment values. Study this as an argument-rewrite test: its point is proving SystemTap records actual register/syscall inputs, not high-level wrapper call expressions.

## `sources/systemtap/testsuite/systemtap.syscall/bind.c`
Network-syscall coverage for `bind` across `AF_INET`, `AF_UNIX`, invalid pointers, bad lengths, and non-socket fds. Important locals are `sin1`/`sin2`/`sin3` and `sun1`, chosen to produce success, `EADDRINUSE`, `EADDRNOTAVAIL`, and `EINVAL`. Integration role is validating sockaddr pretty-printers; risks are environmental assumptions about unused ports and nonexistent local interface addresses.

## `sources/systemtap/testsuite/systemtap.syscall/bpf.c`
Tiny `bpf(2)` coverage gated by `__NR_bpf`. It creates a simple hash map via `union bpf_attr`, then tests invalid command, bad attr pointer, and huge size cases; expected output also tolerates `ni_syscall` when unsupported. Study notes: this file is about decoding `BPF_MAP_CREATE` command names and mixed support levels across kernels.

## `sources/systemtap/testsuite/systemtap.syscall/brk.c`
Very small `brk`/`sbrk` coverage. It captures current program break via `sbrk(0)`, calls `brk` with that value, then with `(void *)-1` to test pointer formatting. Integration role is pure syscall-string validation; there is little application behavior beyond ABI exercise.

## `sources/systemtap/testsuite/systemtap.syscall/capability.c`
Direct `capget`/`capset` syscall test using kernel capability structs and no libc wrappers. It performs one nominal self-query/set sequence and then invalid header/data pointer variants. Study notes: this is ABI-structure coverage; success depends on kernel capability API presence, and the formatter must distinguish pointer faults from permission errors.

## `sources/systemtap/testsuite/systemtap.syscall/chmod.c`
Broad ownership/permission syscall coverage for `chmod`, `fchmod`, `fchmodat`, `chown`, `fchown`, `fchownat`, `lchown`, and legacy 16-bit syscall spellings on non-64-bit targets. `GLIBC_SUPPORT` gates at-* wrappers, and many staptest patterns explicitly allow libc fallback to `fchmodat`/`fchownat`. Study notes: this file is dense with syscall aliasing, uid/gid sentinel `-1` handling, and cross-ABI name differences.

## `sources/systemtap/testsuite/systemtap.syscall/chroot.c`
Minimal `chroot` coverage with `mlockall` and two calls: `"/tmp"` and bad pointer. Purpose is argument pretty-printing and fault reporting, not actual root change success. Risk is permission sensitivity, but the test expects failure.

## `sources/systemtap/testsuite/systemtap.syscall/clock.c`
Large time-syscall coverage file spanning `time`, `gettimeofday`, `settimeofday`, `clock_gettime`, `clock_settime`, `clock_getres`, `clock_nanosleep`, optional `stime`, `adjtimex`, and `clock_adjtime`. It uses raw syscalls heavily, guards glibc-version landmines that would segfault, and intentionally mixes valid and invalid clocks/pointers to test formatting of time structs and `struct timex`. Study notes: this is one of the richer syscall ABI fixtures, especially for wrapper substitution and 32-on-64 compatibility hazards.

## `sources/systemtap/testsuite/systemtap.syscall/clone.c`
Coverage for `clone`/`clone2` plus `wait4`, with architecture-specific raw-syscall argument ordering handled by `__clone`. It first creates real child processes via `clone` or `clone2`, then runs invalid-flag and bad-pointer cases that should fail without leaking children. Integration role is both normal/failing fork-like tracing and ABI-order verification; study the detailed comments explaining why `clone` is architecture-fragmented.

## `sources/systemtap/testsuite/systemtap.syscall/connect.c`
Creates a temporary TCP server via `fork` to exercise `connect` success, then runs invalid pointer/length/fd cases, plus `ECONNREFUSED` and bogus address-family failures. Key symbols are `start_server`, `do_child`, and shared `sfd`. Risks are environmental timing/port assumptions and explicit child cleanup with `SIGKILL`, but that is intentional for deterministic trace generation.

## `sources/systemtap/testsuite/systemtap.syscall/copy_file_range.c`
Feature-gated coverage for `copy_file_range`, with a local wrapper for pre-glibc-2.27 environments. It creates input/output files, performs a successful copy, then tests invalid fds, invalid offset pointers, huge lengths, and nonzero flags. Study notes: important here is correct rendering of 64-bit `loff_t` and the wrapper split between libc and raw syscall.

## `sources/systemtap/testsuite/systemtap.syscall/dcookie.c`
Covers `lookup_dcookie`, including architecture-specific splitting of 64-bit `cookie_t` into syscall arguments on some ABIs. It issues only failing cases, because the syscall is niche and typically unavailable for ordinary users. Integration role is mainly ABI marshalling validation; the wrapper logic is the interesting part.

## `sources/systemtap/testsuite/systemtap.syscall/dir.c`
Baseline directory-operation coverage for `mkdir`, `chdir`, `open`, `fchdir`, `rmdir`, and optional `mkdirat`. It uses real filesystem objects to obtain normal success traces, then invalid pointers/fds/modes for failure cases; many patterns allow libc routing via `mkdirat`/`unlinkat`/`openat`. Study notes: compare with `arg_write/dir.c` to see the normal vs rewritten-argument variants.

## `sources/systemtap/testsuite/systemtap.syscall/domainname.c`
Covers `setdomainname` and implicitly `getdomainname`, noting that `getdomainname()` usually routes through `sys_uname()` and is therefore not asserted directly. The test deliberately avoids a successful `setdomainname` to prevent mutating host state and instead exercises bad pointer and bad length. Integration role is safety-conscious syscall coverage.

## `sources/systemtap/testsuite/systemtap.syscall/dup.c`
Coverage for `dup`, `dup2`, and optionally `dup3`, including corner cases like `dup2(oldfd == newfd)` and invalid flags for `dup3`. The staptest patterns explicitly tolerate libc using `dup3(..., 0)` or even `fcntl(F_GETFL)` for some cases. Study notes: this file is about syscall aliasing and flag decoding more than file-descriptor logic.

## `sources/systemtap/testsuite/systemtap.syscall/eventfd.c`
Tests `eventfd` and `eventfd2` behavior when available, mixing plain calls, `EFD_NONBLOCK`, `EFD_CLOEXEC`, negative initial counts, and invalid flags. It also forces raw `SYS_eventfd` to distinguish legacy vs newer syscall decoding. Integration role is flag pretty-print coverage; main risk is feature variability across kernels/libc.

## `sources/systemtap/testsuite/systemtap.syscall/execve.c`
Focused `execve` coverage. It first issues three bad-argument combinations to validate pointer/vector rendering, then performs a real `execve("/bin/true", ...)`, so control flow ends there on success. Study notes: useful for argv/envp pretty-printing, and the successful case means this fixture intentionally does not return to its own `main`.

## `sources/systemtap/testsuite/systemtap.syscall/execveat.c`
`execveat` coverage via raw syscall wrapper, gated by `SYS_execveat`. It runs several bad-argument cases, an empty-filename case, and then a real `/bin/true` launch with `dirfd = -1`, while allowing unsupported kernels via `ni_syscall` in expected output. Integration role is newer exec ABI coverage with vector formatting similar to `execve`.

## `sources/systemtap/testsuite/systemtap.syscall/exit.c`
Single-purpose raw `SYS_exit` coverage. It avoids libc `exit()` because modern glibc routes to `exit_group()`, and the staptest only cares that `exit (-1)` is observed. This is pure syscall-selection testing.

## `sources/systemtap/testsuite/systemtap.syscall/exit_group.c`
Equivalent one-liner for `SYS_exit_group`, which has no libc wrapper. Its only role is ensuring the tapset sees `exit_group (-1)`. No broader logic exists.

## `sources/systemtap/testsuite/systemtap.syscall/fadvise64.c`
Covers both `posix_fadvise` and raw `fadvise64` variants, with a custom wrapper for the older syscall and powerpc argument splitting. It stresses large 64-bit offsets/lengths, invalid advice values, and bad fds so the tracer must format 64-bit integers correctly across 32/64-bit builds. Study notes: this is a good ABI-width test fixture.

## `sources/systemtap/testsuite/systemtap.syscall/fallocate.c`
Feature-gated `fallocate` coverage with a wrapper that chooses libc `fallocate64`/`fallocate` or raw syscall depending on environment, including powerpc split-arg handling. It tests nominal preallocation plus invalid fd, mode, offset, and length cases. Integration role is 64-bit argument decoding and flag-name rendering.

## `sources/systemtap/testsuite/systemtap.syscall/fanotify.c`
Covers `fanotify_init` and `fanotify_mark` when glibc >= 2.13. It creates a real file, sets a mark, mutates the file to generate events, reads the event buffer, then explores invalid flags/fds/path pointers; comments note root/CAP_SYS_ADMIN requirements. Risks are privilege dependence and fanotify support variability, but that is part of the expected surface.

## `sources/systemtap/testsuite/systemtap.syscall/file_getattr.c`
Coverage for newer `file_getattr`, guarded by `__NR_file_getattr` and using a local `struct file_attr` copy. It tests invalid combined arguments, missing file, null pointers, zero `usize`, and one successful fetch on a prepared file. Study notes: this is forward-looking syscall coverage tied to newer kernel headers, so presence checks matter.

## `sources/systemtap/testsuite/systemtap.syscall/file_setattr.c`
Sibling to `file_getattr.c` for `file_setattr`, with the same locally defined `struct file_attr` and syscall wrapper. After failure cases, it writes a small attribute struct `{..., fa_cowextsize = 1}` to a test file and expects success. Integration role is new-filesystem-attribute ABI coverage; risk is kernel/filesystem-specific support.

## `sources/systemtap/testsuite/systemtap.syscall/flock.c`
Simple `flock(2)` exerciser. It creates a temp file, acquires/releases shared and exclusive locks, then probes invalid fd and invalid operation handling. Study notes: the fixture intentionally remarks that `flock(fd, -1)` effectively behaves like `LOCK_SH`, so it unlocks afterward to leave state clean.

## `sources/systemtap/testsuite/systemtap.syscall/forkwait.c`
Covers `fork`, `wait4`, `getpid`, `getppid`, and raw `gettid`. It allows libc to implement `fork` via `clone`/`clone2`, then uses a short-lived child so `wait4` has something to reap. Integration role is process-lifecycle tracing and syscall alias recognition.

## `sources/systemtap/testsuite/systemtap.syscall/futex.c`
Rich futex ABI coverage via raw `SYS_futex`. It uses shared anonymous memory and a real parent/child wait/wake sequence for one successful `FUTEX_WAKE`, then runs a broad matrix across `FUTEX_WAIT`, `CMP_REQUEUE`, `WAKE_BITSET`, `WAKE_OP`, and others with bad pointers and op-specific argument forms. Study notes: this file is valuable because futex argument semantics change with `op`, and the tracer must decode those variants correctly.

## `sources/systemtap/testsuite/systemtap.syscall/futimes.c`
Covers legacy and newer timestamp-setting syscalls: `utime`, `utimes`, `futimesat`, and `utimensat`, all via raw `syscall`. It builds `timeval`, `timespec`, and `utimbuf` examples, including `UTIME_NOW`/`UTIME_OMIT`, then invalid pointer/flag variants. Integration role is time-structure pretty-print coverage across multiple historical APIs.

## `sources/systemtap/testsuite/systemtap.syscall/fxattr.c`
File-descriptor-based extended attribute coverage. It creates a file, writes both ASCII and binary xattrs (`array` shows endian-sensitive rendering), then exercises `fgetxattr`, `flistxattr`, and `fremovexattr` plus a standard set of invalid fd/name/value/size/flags cases. Study notes: endian-conditional expected strings are the ABI-sensitive part here.

## `sources/systemtap/testsuite/systemtap.syscall/getcpu.c`
Raw `getcpu` coverage when `__NR_getcpu` exists. It allocates output slots plus an oversized fake tcache buffer, performs a successful call, and then bad-pointer variants for each parameter. Integration role is straightforward pointer/fault formatting.

## `sources/systemtap/testsuite/systemtap.syscall/getdents.c`
Direct coverage for `getdents` and `getdents64`, with manually declared `struct linux_dirent*` pointers and raw syscalls. It opens `"."`, allocates a 512-byte buffer, runs successful and failing calls, and expects both variants to be rendered as `getdents` in output. Study notes: this is classic low-level ABI coverage for obsolete vs current directory-entry formats.

## `sources/systemtap/testsuite/systemtap.syscall/getgroups.c`
Covers `getgroups` plus legacy direct `SYS_getgroups` on non-64-bit systems. It issues normal, negative-size, and bad-buffer calls using `gidset[NGROUPS]`. Integration role is simple syscall formatting, with the 16-bit/legacy path only relevant on older ABIs.

## `sources/systemtap/testsuite/systemtap.syscall/getitimer.c`
Minimal `getitimer` coverage for `ITIMER_REAL`, `ITIMER_VIRTUAL`, and `ITIMER_PROF`, plus invalid timer id and bad output pointer via raw syscall. It exists mostly to validate enum-name rendering and fault handling. There is little state beyond the `itimerval` buffer.

## `sources/systemtap/testsuite/systemtap.syscall/getpeername.c`
Socket introspection coverage for `getpeername`. It prepares an unconnected INET socket, `/dev/null`, and a connected UNIX `socketpair`, then tests EBADF/ENOTSOCK/ENOTCONN/EFAULT cases plus one successful peer lookup. Integration role is sockaddr pointer and error-path decoding.

## `sources/systemtap/testsuite/systemtap.syscall/getpriority.c`
Short coverage for `getpriority` across `PRIO_PROCESS`, `PRIO_PGRP`, invalid `which`, and `PRIO_USER`. It relies on expected errno differences like `ESRCH` vs `EINVAL`. Study notes: this is mostly enum rendering.

## `sources/systemtap/testsuite/systemtap.syscall/getrandom.c`
Raw `getrandom` coverage gated by `__NR_getrandom`. It requests 5 bytes with `GRND_RANDOM`, then tests bad buffer pointer, huge length with `NULL` buffer, and invalid flags; expected output tolerates `ni_syscall` when unsupported. Integration role is flag decoding and pointer/size formatting.

## `sources/systemtap/testsuite/systemtap.syscall/getrlimit.c`
Covers `getrlimit`/`setrlimit`, explicitly allowing implementations via `prlimit64`. It tests normal CPU-limit get/set plus invalid resource ids and bad pointer cases, with comments noting wrapper-induced segfaults that are intentionally skipped. Study notes: useful for understanding how older APIs may be represented by newer kernel syscalls.

## `sources/systemtap/testsuite/systemtap.syscall/getrusage.c`
Simple `getrusage` coverage for `RUSAGE_SELF`, `CHILDREN`, `THREAD`, a Linux-only invalid `RUSAGE_BOTH`, and bad pointers on 64-bit. Purpose is enum decoding and struct-pointer handling. Risk is mainly 32-on-64 wrapper fragility, already documented in comments.

## `sources/systemtap/testsuite/systemtap.syscall/getsid.c`
Tiny fixture for `getsid`. It issues one success (`getsid(1)`) and one failure (`getsid(-1)` -> `ESRCH`). Integration role is basic scalar argument/result tracing.

## `sources/systemtap/testsuite/systemtap.syscall/getsockname.c`
Companion to `getpeername.c` for local socket address retrieval. It binds a stream socket, tests bad fd/non-socket/bad pointer/bad length pointer, then a successful `getsockname`. Study notes: coverage is mainly for sockaddr formatting and `EFAULT` vs `ENOTSOCK` distinctions.

## `sources/systemtap/testsuite/systemtap.syscall/getsockopt.c`
Covers `getsockopt` on a bound stream socket, including invalid fd/non-socket/bad optval pointer/bad optlen pointer, unsupported level/option combinations, and one valid `SO_OOBINLINE` query. Integration role is decoding `SOL_SOCKET`, `SOL_IP`, `SOL_UDP`, and option names. Risk is some errno values can vary by kernel, hence the careful choices.

## `sources/systemtap/testsuite/systemtap.syscall/handle_at.c`
Feature-gated coverage for `name_to_handle_at` and `open_by_handle_at`. It creates a file, first probes `handle_bytes` sizing, reallocates the `file_handle`, then opens by handle and runs many invalid-arg cases. Study notes: this is one of the few tests that exercises a two-phase ABI contract, where output buffer sizing changes between calls.

## `sources/systemtap/testsuite/systemtap.syscall/hostname.c`
Covers raw `gethostname` when present, `uname`, and failing `sethostname` cases. It intentionally avoids a successful `sethostname` to keep the host unchanged, and comments explain that libc may implement `gethostname` through `uname`. Integration role is hostname/utsname argument tracing with safety around host-global state.

## `sources/systemtap/testsuite/systemtap.syscall/inotify.c`
Coverage for `inotify_init`, `inotify_init1`, `inotify_add_watch`, and `inotify_rm_watch`. It performs one normal watch cycle on `/tmp`, then invalid fd/path/mask and bad init flags, with comments about large flag strings on 32-bit kernels. Study notes: useful for event-mask pretty-printing and syscall aliasing between `inotify_init` and `inotify_init1(0)`.

## `sources/systemtap/testsuite/systemtap.syscall/ioctl.c`
Very small generic `ioctl` coverage using `/dev/net/tun` and `TUNGETFEATURES`. It tests a nominal call plus bad fd, invalid request, and bad arg pointer. Integration role is generic ioctl-number tracing rather than decoding specific ioctl payloads.

## `sources/systemtap/testsuite/systemtap.syscall/ioperm.c`
Covers raw `ioperm` and, on x86, `iopl`, with comments noting expected `ENOSYS` on some arches. It tests normal and invalid numeric ranges/levels. Study notes: this is architecture-conditioned low-level privilege syscall coverage; availability matters more than logic.

## `sources/systemtap/testsuite/systemtap.syscall/ioprio.c`
Direct coverage for `ioprio_set` and `ioprio_get`, using local copies of `IOPRIO_*` enums and the `IOPRIO_PRIO_VALUE` bit encoding macro. It exercises normal user/process priority queries/sets and invalid `which`, `who`, and `ioprio` values. Integration role is bitfield/name rendering.

## `sources/systemtap/testsuite/systemtap.syscall/itimer.c`
Broader timer coverage for `setitimer` and `getitimer` with real signal handlers installed for all three timer classes. It performs several successful configurations, then invalid timer ids and bad pointer cases, skipping combinations known to segfault compat wrappers. Study notes: compare with `alarm.c`; this file stays at the set/get-itimer API level rather than wrapper aliases like `alarm()`.

## `sources/systemtap/testsuite/systemtap.syscall/kcmp.c`
Coverage for `kcmp` when available, with a local enum copy because older headers may lack `linux/kcmp.h`. It compares a file descriptor against itself for a nominal case, then tests invalid pids, type, and indices; expected output allows `ni_syscall`. Integration role is mainly syscall-number/name coverage for a niche comparison API.

## `sources/systemtap/testsuite/systemtap.syscall/kexec_load.c`
Covers `kexec_load` and optionally `kexec_file_load`, after explicitly dropping `CAP_SYS_BOOT` via `capget`/`capset` to prevent success. It tests valid-looking but permission-denied loads plus a wide invalid-argument matrix for entry, segments, flags, fds, cmdline pointer, and length. Study notes: interesting because it combines capability manipulation with syscall coverage to force safe failure paths.

## `sources/systemtap/testsuite/systemtap.syscall/keyctl.c`
Large integration-style key-management fixture spanning `keyctl`, `add_key`, and `request_key`. It exercises many named man-page scenarios: session keyrings, user keys, keyring creation/link/unlink/search/update/revoke/clear/chown/setperm, optional persistent/security/instantiate variants, and invalid raw calls. Integration role is comprehensive syscall/tapset coverage for a complex multiplexed API; study notes are the many command-specific argument shapes and deliberate avoidance of irreversible operations.

## `sources/systemtap/testsuite/systemtap.syscall/kill.c`
Simple `kill` coverage, gated by feature macros for libc support. It ignores `SIGUSR1`, places the process in its own group, then tests one safe real signal send and two invalid-signal cases, including `pid = -1` without risking broadcast termination. Study notes: safety constraints drive the chosen argument combinations.

## `sources/systemtap/testsuite/systemtap.syscall/link.c`
Covers hard links, symlinks, and readlink variants: `link`, `linkat`, `symlink`, `symlinkat`, `readlink`, and `readlinkat`. `GLIBC_SUPPORT` gates at-* variants, and the test creates real links plus invalid path/dirfd/flags/buffer/size cases while allowing wrapper substitution. Integration role is pathname and flag rendering across related filesystem syscalls.

## `sources/systemtap/testsuite/systemtap.syscall/listen.c`
Small socket coverage for `listen`. It creates stream and datagram sockets plus `/dev/null`, then validates EBADF, ENOTSOCK, EOPNOTSUPP, success on stream sockets, and behavior with backlog `-1`. Study notes: focus is argument and errno capture, not server functionality.

## `sources/systemtap/testsuite/systemtap.syscall/lseek.c`
Coverage for `lseek` plus raw `_llseek` where available. It writes a file, performs nominal seeks, then tests bad fd, negative offsets, invalid `whence`, and direct `_llseek` high/low 32-bit combinations with bad result pointers. Integration role is especially strong for 64-bit offset formatting and libc-vs-kernel syscall name resolution.

## `sources/systemtap/testsuite/systemtap.syscall/lsm_get_self_attr.c`
New LSM ABI coverage for `lsm_get_self_attr`, gated by `__NR_lsm_get_self_attr`. It intentionally probes invalid `attr`, null size pointer, invalid flags combinations, undersized buffers, and unsupported mixed attrs using `struct lsm_ctx`. Study notes: this is syscall-surface coverage for a very recent interface, so exact errno behavior is the main object under test.

## `sources/systemtap/testsuite/systemtap.syscall/lsm_set_self_attr.c`
Parallel coverage for `lsm_set_self_attr`. It mirrors the get-side invalid cases and uses the same `struct lsm_ctx`/size variables, expecting `EINVAL`, `E2BIG`, or related failures. Integration role is symmetrical new-ABI support testing.

## `sources/systemtap/testsuite/systemtap.syscall/lxattr.c`
Path-based extended attribute sibling to `fxattr.c`, covering `lsetxattr`, `lgetxattr`, `llistxattr`, and `lremovexattr`. It uses the same ASCII/binary payload strategy with endian-sensitive expected strings, but operates on paths rather than fds and avoids following symlinks by API contract. Study notes: this is another good endian/size formatting fixture.

## `sources/systemtap/testsuite/systemtap.syscall/madvise.c`
Exercises many `madvise` advice constants on a real file mapping. It writes a 40 KB temp file, `mmap`s it, tests invalid pointer/size/advice, then walks through common and less common flags like `MADV_FREE`, `HWPOISON`, `MERGEABLE`, `HUGEPAGE`, `DONTDUMP`, etc., sometimes ignoring return values. Integration role is large enum-string coverage; risks include kernel log noise for poison/offline advice, explicitly documented.

## `sources/systemtap/testsuite/systemtap.syscall/membarrier.c`
Short `membarrier` coverage if `SYS_membarrier` exists. It queries supported commands, issues `MEMBARRIER_CMD_SHARED`, then invalid cmd/flags cases. The role is mostly numeric-to-name formatting for a newer synchronization syscall.

## `sources/systemtap/testsuite/systemtap.syscall/memfd_create.c`
Raw `memfd_create` coverage because libc lacks/lagged wrapper support. It issues one valid call with `MFD_CLOEXEC|MFD_ALLOW_SEALING`, then bad name pointer and invalid flags cases, allowing `ni_syscall` on unsupported kernels. Study notes: useful for anonymous-fd syscall coverage and flag-name rendering.

## `sources/systemtap/testsuite/systemtap.syscall/memfd_secret.c`
Very small `memfd_secret` coverage via raw syscall, gated by `__NR_memfd_secret`. It only tests one successful-looking call with `O_CLOEXEC` and closes the returned fd. Integration role is presence/basic formatting for a new memory-secrecy syscall.

## `sources/systemtap/testsuite/systemtap.syscall/mempolicy.c`
Coverage for `get_mempolicy` and `set_mempolicy` using local syscall wrappers, avoiding libnuma dependency. It checks one nominal query/set path and then invalid mode, mask pointer, `maxnode`, and flags combinations, with `ni_syscall` accepted on unsupported kernels. Study notes: this file is mostly about MPOL flag/name rendering and 64-bit scalar formatting.

## `sources/systemtap/testsuite/systemtap.syscall/mincore.c`
Minimal `mincore` coverage with null, bad-address, huge-length, and bad-vec-pointer inputs. There is no mapped-memory success case; the goal is simply validating argument formatting and architecture-dependent bad-pointer printing. Very low-level ABI surface.

## `sources/systemtap/testsuite/systemtap.syscall/mknod.c`
Covers `mknod` and raw `mknodat`, using `mlockall` and several file types/modes. It creates ordinary files successfully, then bad pointers, invalid modes, explicit device numbers, and invalid dirfds across multiple `S_IF*` kinds. Study notes: this fixture is good for mode-bit pretty-printing and libc-vs-kernel call substitution.

## `sources/systemtap/testsuite/systemtap.syscall/mmap.c`
One of the broadest memory-management fixtures: covers `mmap`, `munmap`, `msync`, `mlock`, `mlock2`, `mlockall`, `munlock`, `munlockall`, `mprotect`, and `mremap`. It creates real file and anonymous mappings, varies offsets/page sizes/flags, and explores numerous bad-pointer, huge-length, and exotic flag cases (`MAP_HUGETLB`, `MAP_STACK`, `MAP_32BIT`, `MLOCK_ONFAULT`, etc.). Integration role is syscall/tapset coverage for dense flag sets and 64-bit args; study notes are the many architecture/glibc exceptions documented inline.

## `sources/systemtap/testsuite/systemtap.syscall/modify_ldt.c`
Coverage for `modify_ldt` where supported and not on `powerpc64`. It reads the LDT with `func = 0`, then tests invalid function id, bad buffer pointer, and huge bytecount. Integration role is niche x86 segmentation ABI coverage.

## `sources/systemtap/testsuite/systemtap.syscall/module.c`
Covers module-management syscalls `init_module`, optional `finit_module`, and `delete_module` via raw wrappers. The file deliberately expects failure for all operations, both for permissions and to avoid building/removing real modules; it uses `/dev/null` for `finit_module` and a bizarre fake module name for deletion. Study notes: safety-by-forced-failure is the key design choice.

## `sources/systemtap/testsuite/systemtap.syscall/mount.c`
Filesystem-mount coverage for `mount`, `umount`, and `umount2`. It issues one representative bind/ext2 mount call and several unmounts with different `MNT_*` flags, then invalid source/target/fstype/data pointers and all-bits-set flag combinations. Integration role is mount-flag pretty-printing; risks are permission-sensitive global syscalls, so failures are expected.

## `sources/systemtap/testsuite/systemtap.syscall/mq.c`
Comprehensive POSIX message queue fixture spanning `mq_open`, `mq_getsetattr`, `mq_notify`, `mq_send`/`mq_timedsend`, `mq_receive`/`mq_timedreceive`, `mq_close`, and `mq_unlink`. It performs a real queue round-trip with notification, then a wide invalid-argument matrix, sometimes resorting to raw syscalls because glibc wrappers segfault on bad descriptors/timespecs. Study notes: this file is strong coverage for struct `mq_attr`, `sigevent`, and timeout ABI formatting.

## `sources/systemtap/testsuite/systemtap.syscall/msg_queue.c`
System V message queue coverage using `msgget`, `msgsnd`, `msgrcv`, and `msgctl`. It creates a private queue, sends/receives a `struct msg_buf`, removes the queue, then explores invalid ids, pointers, sizes, types, flags, and control commands. Integration role is SysV IPC syscall decoding, including optional `IPC_64` pretty-print behavior.

## `sources/systemtap/testsuite/systemtap.syscall/net1.c`
Small integration test covering `socket`, `fcntl`, `bind`, `listen`, and `accept` together. It creates a nonblocking TCP listener on port 8765, expects `accept` to fail with `EAGAIN`, then validates bad `fcntl` cases. Study notes: unlike many pure-failure fixtures, this one checks interaction between socket setup and file-status flags.

## `sources/systemtap/testsuite/systemtap.syscall/nice.c`
Raw `nice` syscall coverage when available. It calls increments of `1`, `0`, and `-1`, explicitly avoiding libc `nice()` because that wrapper may be implemented via `getpriority`/`setpriority`. Integration role is syscall identity coverage rather than scheduling semantics.

## `sources/systemtap/testsuite/systemtap.syscall/numa.c`
NUMA syscall coverage for `mbind`, `move_pages`, and `migrate_pages`, gated individually by `__NR_*`. It uses anonymous memory and small page arrays for nominal calls, then a broad invalid-argument matrix while tolerating `ENOSYS` on unsupported systems. Study notes: this is another syscall surface mainly about policy/flag decoding rather than actual NUMA migration behavior.

## `sources/systemtap/testsuite/systemtap.syscall/openclose.c`
Extensive open-family coverage for `creat`, `open`, `openat`, and `close`, with `GLIBC_SUPPORT` and a custom `__open` wrapper for glibc 2.26+ where `open()` may route to `openat()`. It tests many flag/mode combinations, success/failure cases, bad path pointers, invalid flags, and close-on-invalid-fd behavior. Integration role is especially important for wrapper substitution and open-flag pretty-printing across libc versions.

## `sources/systemtap/testsuite/systemtap.syscall/perf_event.c`
Coverage for `perf_event_open` via raw syscall and a simple software event (`PERF_COUNT_SW_CPU_CLOCK`). It opens an event, sleeps, disables and reads it, then tests bad attr pointer, pid, and flags. Study notes: useful for `struct perf_event_attr` pointer handling and flag rendering on a capability-sensitive syscall.

## `sources/systemtap/testsuite/systemtap.syscall/personality.c`
Very small `personality` coverage. It passes `0xffffffff`, `0x12345678`, and `-1`, with comments noting historical kernel type-width changes from `ulong` to `uint32`. Integration role is numeric formatting across ABI expectations.

## `sources/systemtap/testsuite/systemtap.syscall/pgid.c`
Coverage for `getpgrp`, `getpgid`, and `setpgid`. It records the current pid/group, tolerates libc implementing `getpgrp()` as `getpgid(0)`, sets the process group, and checks invalid pid/pgid errors. Study notes: primarily process-group enum/result tracing.

## `sources/systemtap/testsuite/systemtap.syscall/pipe.c`
Simple coverage for `pipe` and `pipe2`, including `pipe2(..., 0)` to distinguish it from `pipe`, plus `O_CLOEXEC`, `O_NONBLOCK`, bad array pointer, and invalid flags. Integration role is fd-array/result formatting and flag decoding. Very little logic beyond setup.

## `sources/systemtap/testsuite/systemtap.syscall/pivot_root.c`
Raw `pivot_root` coverage, intentionally not attempting a valid environment. After `mlockall`, it issues one plausible call and two bad-pointer variants. Integration role is just syscall presence and path-argument formatting for a dangerous root-changing API.

## `sources/systemtap/testsuite/systemtap.syscall/pkey.c`
Coverage for memory protection keys: `pkey_alloc`, `pkey_mprotect`, and `pkey_free`. It allocates a page, gets a pkey with `PKEY_DISABLE_ACCESS`, applies it, frees it, then explores invalid flags, lengths, protections, and pkey numbers. Study notes: useful for comparing `pkey_mprotect` formatting against ordinary `mprotect`.

## `sources/systemtap/testsuite/systemtap.syscall/poll.c`
Baseline epoll/poll fixture using direct libc/raw wrappers rather than rewritten args. It covers `epoll_create{,1}`, `epoll_ctl`, `epoll_wait`, `epoll_pwait`, `poll`, and `ppoll`, with architecture-specific expectations where libc routes `poll` through `ppoll` or `epoll_wait` through `epoll_pwait`. Integration role is broad readiness-syscall flag/timeout/sigmask formatting.


