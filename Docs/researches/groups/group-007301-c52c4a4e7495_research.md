## `sources/lttng-modules/include/instrumentation/syscalls/powerpc-32-syscalls_pointers.h`
- Purpose: auto-generated PowerPC 32-bit syscall trace description for pointer-bearing syscalls. In normal mode it emits `SC_LTTNG_TRACEPOINT_EVENT(...)` definitions; with `CREATE_SYSCALL_TABLE` it emits `TRACE_SYSCALL_TABLE(...)` number/arity mappings.
- Important symbols/config: `CREATE_SYSCALL_TABLE` switches between metadata generation and syscall-number table generation. `OVERRIDE_32_*` and `OVERRIDE_TABLE_32_*` let hand-written overrides replace generated entries. `sc_in`, `sc_out`, `sc_inout`, `ctf_user_string`, and `ctf_integer` encode argument direction and trace-field shape.
- Dependencies: pulls in `<lttng/tracepoint-event.h>`, `<linux/syscalls.h>`, `powerpc-32-syscalls_pointers_override.h`, and `syscalls_pointers_override.h`; `define_trace.h` is intentionally included outside the guard to instantiate trace definitions.
- Integration role: this is the PPC-specific pointer-syscall catalog selected by higher-level dispatch headers when `CONFIG_PPC` is enabled. It covers both trace event schemas and syscall ABI numbering for the PPC 32-bit ABI snapshot noted in the banner (`3.0.34`).
- Risks/study notes: as generated code, correctness depends on the generator and kernel-header vintage. Pointer/user-buffer handling is mostly shallow for many syscalls (often pointer values or direct strings, not deep structure decoding), so trace fidelity varies by syscall. Watch for mismatches between argument direction annotations and actual kernel semantics when comparing against hand-written overrides.

## `sources/lttng-modules/include/instrumentation/syscalls/powerpc-32-syscalls_pointers_override.h`
- Purpose: PPC-specific manual corrections layered on top of the generated pointer-syscall header.
- Important symbols/config: `OVERRIDE_TABLE_32_mmap2` suppresses generated table handling for `mmap2`; `OVERRIDE_32_pipe` replaces the default `pipe` event so `fildes` is emitted as `ctf_user_array(int, ..., 2)` instead of a raw pointer. In table mode it explicitly registers `execve` and `clone`.
- Dependencies: relies on the same LTTng tracepoint macros as the generated file and is included before generic overrides, so it can preempt generated definitions.
- Integration role: fixes PPC trace readability where the generator’s generic pointer treatment is too weak, and restores missing table entries that the generic generation path does not handle as desired.
- Risks/study notes: this file is intentionally sparse, so PPC behavior is mostly inherited from generated output. The split between event override and table override means both halves must stay aligned; otherwise tracing metadata and syscall-number registration can diverge.

## `sources/lttng-modules/include/instrumentation/syscalls/syscalls_integers.h`
- Purpose: architecture selector for integer-only syscall trace headers.
- Important symbols/config: preprocessor gating on `CONFIG_X86_64`, `CONFIG_X86_32`, `CONFIG_ARM`, `CONFIG_PPC`, `CONFIG_CPU_MIPS32`, and `CONFIG_ARM64`.
- Dependencies: directly includes per-arch generated integer headers such as `x86-64-syscalls_integers.h` and `powerpc-32-syscalls_integers.h`.
- Integration role: central include point used by the syscall instrumentation layer to pull in the correct ABI-specific integer syscall set at build time.
- Risks/study notes: multiple architecture config symbols being simultaneously defined would include multiple ABI headers into one TU; the build system presumably prevents that, but the header itself does not enforce exclusivity.

## `sources/lttng-modules/include/instrumentation/syscalls/syscalls_integers_override.h`
- Purpose: shared hand-written overrides for integer-argument syscalls, mainly to improve semantic decoding of bitfields and ABI quirks.
- Important symbols/config: `CONFIG_LTTNG_EXPERIMENTAL_BITWISE_ENUM` enables richer enum/bitfield metadata for `mmap` and `fcntl`. `OVERRIDE_32_mmap`/`OVERRIDE_64_mmap` replace default mmap tracing; `OVERRIDE_32_fcntl`/`OVERRIDE_64_fcntl` replace `fcntl` only in experimental mode. Kernel-version guards selectively expose newer flag constants.
- Dependencies: depends heavily on LTTng custom-field/type macros, kernel constants like `MAP_*`, `PROT_*`, `F_*`, and byte-order macros to build CTF layouts.
- Integration role: shared across architectures via generated per-arch headers, so one override definition can refine multiple ABIs at once.
- Risks/study notes: this file trades simplicity for richer trace semantics. The custom split of `mmap(flags)` into mapping type plus options depends on fixed reserved-bit assumptions; if kernel ABI semantics change, readers and writers must stay synchronized. Study the `ctf_custom_field` path carefully: writer emits one integer, reader interprets it as a struct.

## `sources/lttng-modules/include/instrumentation/syscalls/syscalls_pointers.h`
- Purpose: architecture selector for pointer-bearing syscall trace headers.
- Important symbols/config: same config-based fan-out pattern as `syscalls_integers.h`, with `CONFIG_PPC` selecting `powerpc-32-syscalls_pointers.h`, etc.
- Dependencies: per-architecture generated pointer headers.
- Integration role: common include shim so the build picks the correct pointer-syscall ABI description without call sites needing arch-specific paths.
- Risks/study notes: like the integer selector, it assumes mutually exclusive architecture configuration at build time.

## `sources/lttng-modules/include/instrumentation/syscalls/syscalls_pointers_override.h`
- Purpose: shared manual overrides for pointer-heavy syscalls where raw pointer logging is not useful enough or where extra decoding is needed.
- Important symbols/config: overrides include `execve`, `clone`, `getcpu`, `pipe2`, `socketpair`, `open`/`openat` under `CONFIG_LTTNG_EXPERIMENTAL_BITWISE_ENUM`, and large custom event-code implementations for `select`, `pselect6`, `poll`, `ppoll`, `epoll_ctl`, `epoll_wait`, and `epoll_pwait`. It also contains compatibility handling for `sigaction`.
- Dependencies: extensive use of LTTng `SC_LTTNG_TRACEPOINT_EVENT_CODE`, `TP_locvar`, custom CTF types, mempool helpers (`lttng_tp_mempool_alloc/free`), and safe user-copy helper `lib_ring_buffer_copy_from_user_check_nofault`. Architecture guards restrict some overrides to ABIs whose userspace layouts are known.
- Integration role: this is the main “semantic enrichment” layer for pointer syscalls. It turns opaque user pointers into bounded arrays, decoded fd sets, pollfd arrays, epoll event sequences, and structured clone/open flags, improving trace usability without requiring readers to reconstruct userspace memory later.
- Risks/study notes: highest-complexity file in this group. The endian-specific `select` byte-walking macros deserve scrutiny; the big-endian loop starts at `sizeof(long)` and decrements to `0`, which looks like an off-by-one access risk. There is also a visible enum spelling anomaly `SIGVTALR` that may be a typo for `SIGVTALRM`. More generally, all deep-copy paths rely on bounded allocations and best-effort no-fault copying, so traces can legally contain truncated/zero-filled outputs via `overflow` or error fallbacks.

## `sources/lttng-modules/include/instrumentation/syscalls/syscalls_unknown.h`
- Purpose: fallback trace events for syscalls that are not described by the generated/override catalogs.
- Important symbols/config: defines `UNKNOWN_SYSCALL_NRARGS` as `6`; rebinds `TP_PROBE_CB` and `TP_EVENT_NOTIFIER_PROBE_CB` separately for entry and exit events; exposes four events: `syscall_entry_unknown`, `compat_syscall_entry_unknown`, `syscall_exit_unknown`, and `compat_syscall_exit_unknown`.
- Dependencies: LTTng tracepoint macros plus `<linux/syscalls.h>`.
- Integration role: guarantees observability even when a syscall lacks ABI-specific metadata, preserving syscall id plus up to six raw arguments and optional return value.
- Risks/study notes: deliberately lossy. All arguments are captured as raw `unsigned long`, so pointer/string semantics and wider ABI nuances are unavailable. It is useful as a safety net and for spotting generator coverage gaps.

## `sources/lttng-modules/include/instrumentation/syscalls/x86-32-syscalls_integers.h`
- Purpose: auto-generated x86 32-bit integer-syscall trace catalog and syscall-number table.
- Important symbols/config: dual-mode generation again hinges on `CREATE_SYSCALL_TABLE`; `SC_ENTER` further changes behavior so no-argument entry syscalls can share `SC_LTTNG_TRACEPOINT_EVENT_CLASS_NOARGS(syscalls_noargs)` and instances, while non-entry mode emits full exit-side events. Includes both x86-specific and generic override headers before generated content.
- Dependencies: `<lttng/tracepoint-event.h>`, `<linux/syscalls.h>`, `x86-32-syscalls_integers_override.h`, and `syscalls_integers_override.h`.
- Integration role: x86-32 ABI coverage for integer-only syscalls, including older compat-style names (`getuid16`, `ia32_*`, `mmap_pgoff`) and newer syscalls up through the advertised generator source (`6.0.7`). The table section maps syscall names to x86-32 numbers and arities.
- Risks/study notes: because it is generated, the main study value is in structure rather than hand-written logic: no-arg class reuse, override suppression via `OVERRIDE_32_*`, and table emission via `TRACE_SYSCALL_TABLE`. Coverage and numbering are tied to the generator’s header snapshot; compare against the running kernel ABI if exact syscall inventory matters.

## `sources/lttng-modules/include/instrumentation/syscalls/x86-32-syscalls_integers_override.h`
- Purpose: x86-32-specific corrections and suppressions for the generated integer syscall catalog.
- Important symbols/config: when `CONFIG_UID16` is absent, it disables all legacy 16-bit UID/GID syscall events and table entries with `OVERRIDE_32_*` and `OVERRIDE_TABLE_32_*`. It replaces internal `mmap_pgoff` handling with exported `mmap2`, adds a hand-written `sync_file_range` decoder that reconstructs 64-bit offsets from low/high 32-bit halves, and supplies matching table overrides.
- Dependencies: LTTng tracepoint macros and x86-32 ABI knowledge around `mmap2` and split 64-bit arguments.
- Integration role: prevents exposing dead legacy syscalls on kernels without `CONFIG_UID16`, and normalizes tracing to the user-visible x86-32 ABI rather than kernel-internal naming.
- Risks/study notes: this file is a good map of where generic generation is not ABI-accurate enough for x86-32. The low/high recomposition logic is essential for correct analysis of split 64-bit arguments; any mismatch here would silently corrupt decoded offsets and lengths in traces.
