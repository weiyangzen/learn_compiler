## `sources/lttng-modules/include/instrumentation/syscalls/mips-64-syscalls_integers.h`

Purpose: auto-generated LTTng syscall instrumentation for MIPS64 syscalls whose arguments are entirely integer/scalar-like. It emits tracepoint event declarations in normal mode and syscall-number/arity table entries when `CREATE_SYSCALL_TABLE` is defined.

Important symbols/configuration:
- `CREATE_SYSCALL_TABLE` switches between tracepoint-definition mode and table-generation mode.
- `SC_ENTER` further splits entry-side no-arg event instances from exit-side full event declarations.
- Core macros are `SC_LTTNG_TRACEPOINT_EVENT`, `SC_LTTNG_TRACEPOINT_EVENT_CLASS_NOARGS`, `SC_LTTNG_TRACEPOINT_EVENT_INSTANCE_NOARGS`, and `TRACE_SYSCALL_TABLE`.
- Per-syscall override guards (`OVERRIDE_64_*`, `OVERRIDE_TABLE_64_*`) allow replacement/suppression.
- Includes `mips-64-syscalls_integers_override.h` and shared `syscalls_integers_override.h`, then finalizes with `<lttng/define_trace.h>` outside the include guard.

Dependencies:
- `lttng/tracepoint-event.h` for tracepoint macro DSL.
- `linux/syscalls.h` for kernel syscall-related types (`uid_t`, `gid_t`, `aio_context_t`, `timer_t`, etc.).
- Local override headers for arch-specific or global corrections.

Integration role:
- Acts as generated ABI metadata for MIPS64 integer-argument syscalls.
- Table section binds syscall names to MIPS64 syscall numbers and argument counts, e.g. `close -> 6003, 1`, `mips_mmap -> 6009, 6`.
- Normal section records return values and argument directions using `sc_in`, `sc_out`, `sc_inout`.

Risks:
- Generated from “mips-64-syscalls 3.5.0”; syscall numbering/signatures can drift versus newer kernels.
- Compat/ABI-special cases (`32_*`, `n32_*`, `mips_mmap*`) are easy to mis-handle if generator assumptions no longer match kernel ABI.
- Some arguments are marked `sc_inout` for opaque scalars/pointers; trace semantics depend on these annotations being correct.

Study notes:
- No-arg syscalls are optimized through a shared `syscalls_noargs` class on entry.
- Odd syscall identifiers like `32_personality` and `32_ipc` show this file preserves kernel ABI naming rather than C-friendly wrappers.
- `ioctl`, `fcntl`, `ptrace`, and `prctl` are notable because their opaque scalar payloads are traced only as integers, not decoded structs.

## `sources/lttng-modules/include/instrumentation/syscalls/mips-64-syscalls_integers_override.h`

Purpose: arch-specific override hook file for MIPS64 integer syscall instrumentation.

Important symbols/configuration:
- Contains only comments; no `OVERRIDE_*` or `OVERRIDE_TABLE_*` definitions are active.
- Intended as a customization point for replacing generated declarations.

Dependencies:
- Consumed by `mips-64-syscalls_integers.h`.

Integration role:
- Current behavior is a no-op placeholder, so the generated integer syscall definitions/tables are used unchanged.

Risks:
- Because it is empty, any MIPS64 integer syscall quirks must be handled elsewhere or remain uncorrected.
- Future manual edits here would directly alter generated behavior, so divergence from generator output can become hard to audit.

Study notes:
- The file explicitly documents its role as a placeholder, which makes the override mechanism part of the architecture even when unused.

## `sources/lttng-modules/include/instrumentation/syscalls/mips-64-syscalls_pointers.h`

Purpose: auto-generated LTTng instrumentation for MIPS64 syscalls with pointer, string, buffer, or mixed pointer/scalar arguments. Like the integer file, it also emits syscall table entries under `CREATE_SYSCALL_TABLE`.

Important symbols/configuration:
- Same dual-mode structure: tracepoint definitions by default, `TRACE_SYSCALL_TABLE` mappings in table mode.
- Uses `ctf_user_string` for user-visible path/string arguments and `ctf_integer(type *, ...)` for raw pointer capture.
- Direction annotations matter here: `sc_in`, `sc_out`, `sc_inout` distinguish input pointers, output buffers, and mutable buffers.
- Override guards are `OVERRIDE_64_*` and `OVERRIDE_TABLE_64_*`.
- Includes `mips-64-syscalls_pointers_override.h` and shared `syscalls_pointers_override.h`.

Dependencies:
- `lttng/tracepoint-event.h` and `linux/syscalls.h`.
- Many kernel ABI types appear directly: `struct stat`, `sigset_t`, `struct timeval`, `struct msghdr`, `compat_*` types, `struct epoll_event`, `struct iovec`, etc.

Integration role:
- Captures filesystem, signal, IPC, socket, timer, AIO, and compat syscalls whose semantics depend on pointer arguments.
- Table mode maps names to concrete MIPS64 syscall numbers and arities, e.g. `open -> 6002, 3`, `epoll_wait -> 6209, 4`, `prlimit64 -> 6302, 4`.
- Complements the integer header to cover the rest of the syscall ABI surface.

Risks:
- Pointer direction annotations are the correctness-critical part; a wrong `sc_out`/`sc_in` choice changes trace meaning.
- Some pointers are traced as raw addresses instead of dereferenced payloads; useful for ABI accounting, but limited for semantic inspection.
- Compat syscalls (`32_*`) and legacy structs (`olduname`, `oldold_utsname`, `linux_dirent`) make this header especially sensitive to ABI layout assumptions.
- `sys_clone` is absent here by default and only appears via override, so readers must check the override header to see the full table.

Study notes:
- Strings are selectively promoted to `ctf_user_string`; many other pointers remain raw typed addresses, likely to avoid unsafe or expensive dereference logic in generated code.
- The table section is extensive and effectively doubles as an arch-specific syscall ABI manifest.
- Comparing this file with the integer header is the main way to see how the generator partitions syscall signatures.

## `sources/lttng-modules/include/instrumentation/syscalls/mips-64-syscalls_pointers_override.h`

Purpose: MIPS64 pointer-syscall override file with one active table-only customization.

Important symbols/configuration:
- In normal tracepoint mode it defines nothing.
- Under `CREATE_SYSCALL_TABLE`, it defines `OVERRIDE_TABLE_64_sys_clone` and emits `TRACE_SYSCALL_TABLE(clone, clone, 5055, 0)`.

Dependencies:
- Consumed by `mips-64-syscalls_pointers.h`.
- Relies on `TRACE_SYSCALL_TABLE` being available from the including context.

Integration role:
- Adds a `clone` syscall table mapping that is not present in the generated pointer header body.
- Because only table mode is overridden, there is no custom tracepoint event declaration here for `clone`; this file only affects table registration.

Risks:
- The override macro name is `OVERRIDE_TABLE_64_sys_clone`, while the emitted table entry is for `clone`; this asymmetry is intentional here but easy to misread.
- `clone` is declared with arity `0` in the table entry, which is unusual for the syscall ABI and suggests special handling elsewhere; if surrounding code expects real argument count metadata, this entry deserves scrutiny.

Study notes:
- This is a concrete example of why the override headers must be read alongside the generated headers; otherwise the syscall table view is incomplete.

## `sources/lttng-modules/include/instrumentation/syscalls/powerpc-32-syscalls_integers.h`

Purpose: auto-generated LTTng instrumentation for 32-bit PowerPC scalar/integer syscalls, with both tracepoint declarations and syscall table output.

Important symbols/configuration:
- Same architecture as the MIPS headers: `CREATE_SYSCALL_TABLE` toggles mode, `SC_ENTER` distinguishes entry no-arg instances from exit event definitions.
- Includes `powerpc-32-syscalls_integers_override.h` plus shared `syscalls_integers_override.h`.
- Uses the same override pattern (`OVERRIDE_32_*`, `OVERRIDE_TABLE_32_*`).
- Table entries encode PowerPC syscall numbers and argument counts, e.g. `exit -> 1,1`, `socket -> 326,3`, `setns -> 350,2`.

Dependencies:
- `lttng/tracepoint-event.h`, `linux/syscalls.h`, and the override headers.
- Kernel types include `uid_t`, `gid_t`, `aio_context_t`, `timer_t`, `__sighandler_t`, `off_t`, and others.

Integration role:
- Provides the PowerPC 32-bit scalar syscall half of the instrumentation ABI.
- Handles classic syscalls plus newer ones like `eventfd2`, `dup3`, `setns`, and PowerPC-specific override cases supplied by the companion override header.

Risks:
- Generated from “powerpc-32-syscalls 3.0.34”; this is older than the MIPS generator version and more likely to lag kernel syscall evolution.
- Formatting noise in a few `#endif` lines is harmless to preprocessing but suggests generator output is not curated for readability.
- PowerPC syscall ABI subtleties are partly externalized into overrides, so this file alone is not the whole truth for `mmap`-family handling.

Study notes:
- No-arg syscall factoring mirrors the MIPS file, so the tracing framework is architecture-uniform even when syscall numbers differ completely.
- `fcntl64`, `signal`, and `keyctl` show that legacy and newer ABIs coexist in the same generated surface.
- Read this file together with its override header for PowerPC-specific argument reconstruction.

## `sources/lttng-modules/include/instrumentation/syscalls/powerpc-32-syscalls_integers_override.h`

Purpose: PowerPC 32-bit manual corrections for integer-syscall instrumentation, specifically where raw generated signatures are not sufficient.

Important symbols/configuration:
- `OVERRIDE_32_mmap2` replaces/generated a custom `SC_LTTNG_TRACEPOINT_EVENT(mmap2, ...)` that records the return value and six scalar arguments with stronger typing/formatting.
- `OVERRIDE_32_sync_file_range2` defines an endianness-sensitive custom tracepoint event.
- `__BYTE_ORDER` selects little-endian vs big-endian argument ordering for `sync_file_range2`.
- Under `CREATE_SYSCALL_TABLE`, it defines:
  - `OVERRIDE_TABLE_32_mmap` with `TRACE_SYSCALL_TABLE(mmap, mmap, 90, 6)`
  - `OVERRIDE_TABLE_32_mmap2` with `TRACE_SYSCALL_TABLE(mmap2, mmap2, 192, 6)`
  - `OVERRIDE_TABLE_32_sync_file_range2` with `TRACE_SYSCALL_TABLE(sync_file_range2, sync_file_range2, 308, 6)`

Dependencies:
- Included from `powerpc-32-syscalls_integers.h`.
- Uses LTTng tracepoint macros and endian macros from the build environment.

Integration role:
- Corrects ABI-sensitive syscalls whose 64-bit offsets/lengths must be reconstructed from 32-bit halves.
- `sync_file_range2` explicitly combines `offset_*` and `nbytes_*` halves into `loff_t` fields, making traces architecture-endianness aware instead of blindly positional.

Risks:
- Endianness branching is correctness-critical; the wrong branch would silently corrupt traced offsets and lengths.
- This file overrides both event definitions and table entries, so inconsistencies between override and generated files would directly affect trace ABI.
- `mmap` and `mmap2` being manually table-registered indicates generator output alone was not sufficient for PowerPC.

Study notes:
- This is the clearest example in the set of architecture-specific ABI repair logic.
- The use of `ctf_integer_hex` for `mmap2` return/address fields signals that those values are treated as addresses, not generic integers.
- When studying syscall tracing correctness, this file is higher value than the large generated headers because it shows where maintainers had to step in manually.
