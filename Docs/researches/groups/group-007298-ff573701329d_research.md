## `sources/lttng-modules/include/instrumentation/syscalls/arm-32-syscalls_pointers.h`
Purpose: auto-generated ARM 32-bit syscall instrumentation header for pointer-bearing syscalls in LTTng modules, generated from Linux 6.0.7 metadata. It serves two build roles behind `#ifndef CREATE_SYSCALL_TABLE`: tracepoint event declarations/definitions in the normal path, and syscall-number table entries in the `CREATE_SYSCALL_TABLE` path.

Important symbols/configuration:
- `SC_LTTNG_TRACEPOINT_EVENT(...)` defines one tracepoint per syscall, typically capturing `ret` plus pointer/string arguments with direction markers such as `sc_in`, `sc_out`, and `sc_inout`.
- `TRACE_SYSCALL_TABLE(name, abi_name, nr, nargs)` binds tracepoints to ARM EABI syscall numbers and arities.
- Includes `arm-32-syscalls_pointers_override.h` and `syscalls_pointers_override.h`; each event/table entry is guarded by `OVERRIDE_32_*` or `OVERRIDE_TABLE_32_*`.
- Uses `ctf_user_string(...)` for user pointers expected to be strings and `ctf_integer(type, ...)` for raw scalar/pointer values.

Dependencies:
- LTTng tracepoint machinery via `<lttng/tracepoint-event.h>` and `<lttng/define_trace.h>`.
- Kernel syscall/type declarations via `<linux/syscalls.h>`.
- Override headers that can suppress or replace generated definitions.

Integration role:
- This is the main generated ABI map for ARM32 pointer syscalls. Runtime trace decoding depends on the event field layout here, while syscall dispatch depends on the table section’s hardcoded syscall numbers.
- The header spans legacy time32 syscalls and newer interfaces (`io_uring_*`, `openat2`, `clone3`, `landlock_*`, `mount_setattr`, `futex_waitv`), so it bridges old and new ARM32 kernel ABI surface.

Risks:
- Because it is generated, hand edits would be lost and should instead go into override headers.
- Raw pointer capture is common; many fields log addresses rather than dereferenced structures, so trace usefulness depends on separate decoding support.
- Misclassified directions exist as generated policy choices; e.g. some entries use `sc_inout` where a human might expect stricter `in`/`out`, so consumers should not overinterpret those tags.
- Syscall number mismatches would be severe: they would attach the wrong tracepoint to the wrong ABI slot.

Study notes:
- Compare a syscall’s event definition and its `TRACE_SYSCALL_TABLE` entry together; the former defines payload shape, the latter defines ABI binding.
- The split between `ctf_user_string` and plain pointer integers is the key signal for whether LTTng intends to read user memory or just log an address.
- The `*_time32` and non-`*_time32` pairs show how 32-bit compat time ABI evolution is represented.

## `sources/lttng-modules/include/instrumentation/syscalls/arm-32-syscalls_pointers_override.h`
Purpose: ARM32-specific override layer for the generated pointer-syscall header. It selectively disables generated entries, replaces one event definition, and injects table overrides that the generator could not express correctly by default.

Important symbols/configuration:
- `#define OVERRIDE_TABLE_32_mmap2` suppresses the generated table entry for `mmap2`; no replacement is visible in this file, so some other source must supply it.
- `CONFIG_UID16` gates legacy 16-bit UID/GID syscall support. When `CONFIG_UID16` is absent, `OVERRIDE_32_*` or `OVERRIDE_TABLE_32_*` disables instrumentation/table emission for `getgroups16`, `setgroups16`, `lchown16`, `getresuid16`, `getresgid16`, `chown16`.
- `OVERRIDE_32_pipe` replaces the generated `pipe` event with one that records `fildes` as `ctf_user_array(int, ..., 2)` rather than as a single integer pointer.
- In table mode, `OVERRIDE_TABLE_32_execve` and `OVERRIDE_TABLE_32_clone` provide explicit `TRACE_SYSCALL_TABLE(...)` entries.

Dependencies:
- Consumed by `arm-32-syscalls_pointers.h`.
- Relies on LTTng macros like `SC_LTTNG_TRACEPOINT_EVENT`, `ctf_user_array`, and `TRACE_SYSCALL_TABLE`.

Integration role:
- This file is the escape hatch for ABI quirks and config-sensitive omissions. The `pipe` override is especially important because it changes trace payload semantics from “pointer value” to “two returned FDs”.
- The `CONFIG_UID16` guards keep unsupported legacy syscalls from being exposed when the kernel config omits them.

Risks:
- `OVERRIDE_TABLE_32_mmap2` without a visible local replacement means correctness depends on another file; if absent, the syscall would silently disappear from the table.
- Override headers must stay synchronized with generator output and kernel config assumptions; stale overrides could mask newly generated correct definitions.
- The manual table entries for `execve` and `clone` duplicate generated information and can drift if syscall numbering or naming changes.

Study notes:
- This file is the clearest example of intended customization points in the syscall instrumentation system.
- The `pipe` override shows when LTTng chooses to decode user memory contents rather than only logging an address.
- The `CONFIG_UID16` branches matter when studying portability across ARM kernel configurations.

## `sources/lttng-modules/include/instrumentation/syscalls/arm-64-syscalls_integers.h`
Purpose: auto-generated ARM64 syscall instrumentation header for integer-only or scalar-dominant syscalls, generated from Linux 6.0.7 metadata. Like the ARM32 pointer header, it emits either tracepoint definitions or syscall table entries depending on `CREATE_SYSCALL_TABLE`.

Important symbols/configuration:
- `SC_ENTER` introduces a dual-shape API for no-argument syscalls. With `SC_ENTER`, the file defines a shared `syscalls_noargs` event class and per-syscall instances; without it, it defines ordinary exit-side events carrying `ret`.
- `SC_LTTNG_TRACEPOINT_EVENT(...)` covers scalar argument syscalls; most fields use `ctf_integer(...)` with `sc_in`/`sc_inout`.
- `TRACE_SYSCALL_TABLE(...)` binds names to ARM64 syscall numbers and arities; no-arg syscalls in the `SC_ENTER` path map to `syscalls_noargs`.
- Includes `arm-64-syscalls_integers_override.h` and `syscalls_integers_override.h`, with `OVERRIDE_64_*`/`OVERRIDE_TABLE_64_*` guards.

Dependencies:
- LTTng tracepoint infrastructure and Linux syscall type declarations, same pattern as the ARM32 header.
- ARM64 override header for special cases, currently `mmap`.

Integration role:
- This file is the scalar-syscall half of the ARM64 syscall tracing ABI. It contributes both trace schema and syscall-number registration for calls like `ioctl`, `prctl`, `mmap`, `kill`, `membarrier`, `pidfd_*`, and newer syscalls such as `close_range`, `memfd_secret`, `process_mrelease`, `set_mempolicy_home_node`.
- The `SC_ENTER` event-class path reduces duplication for no-argument syscalls and gives entry instrumentation a distinct schema shape from exit instrumentation.

Risks:
- Event semantics differ between `SC_ENTER` and non-`SC_ENTER` builds for no-arg syscalls; tooling must understand whether it is consuming instances of `syscalls_noargs` or standalone exit events.
- Several arguments are marked `sc_inout` even though they are scalar inputs in practice; this appears generator-driven and may blur semantic interpretation.
- As with all generated syscall-number tables, any stale generator/kernel-version mismatch could misbind ABI numbers.

Study notes:
- Start with the no-arg syscall block to understand the `SC_ENTER` specialization, then read the regular scalar events.
- ARM64 `mmap` is present here as six integers, unlike ARM32’s separate `mmap2` handling; that difference is central to cross-arch study.
- The table section is a compact ARM64 syscall index for this “integers” subset and is useful for ABI cross-checking.

## `sources/lttng-modules/include/instrumentation/syscalls/arm-64-syscalls_integers_override.h`
Purpose: minimal ARM64 override header for the integer-syscall generator output. It mostly acts as a placeholder, with one explicit table override for `mmap`.

Important symbols/configuration:
- Comment states this is a placeholder for ARM64 integer syscall overrides.
- In table mode only, `OVERRIDE_TABLE_64_mmap` suppresses the generated `mmap` table entry and immediately re-emits `TRACE_SYSCALL_TABLE(mmap, mmap, 222, 6)` manually.

Dependencies:
- Included by `arm-64-syscalls_integers.h`.
- Uses only `TRACE_SYSCALL_TABLE(...)` from LTTng’s syscall instrumentation macros.

Integration role:
- Keeps an override hook active for ARM64 `mmap` table emission, likely to preserve an explicit customization point or historical workaround even though the replacement matches the visible generated entry exactly.

Risks:
- Since the replacement appears identical to the generated form, the override may be legacy scaffolding; if the generator changes, this manual duplicate could become stale or unnecessary.
- The file offers no non-table override path, so any future event-shape fix would need new definitions here.

Study notes:
- This file is useful mainly as evidence of the override mechanism, not of complex logic.
- The exact duplication for `mmap` suggests maintainers considered that syscall special enough to reserve a manual override path even on ARM64.
