## `sources/lttng-modules/include/instrumentation/syscalls/arm-64-syscalls_pointers.h`
- Purpose: auto-generated arm64 syscall tracing header for pointer-bearing syscalls, split into two modes by `CREATE_SYSCALL_TABLE`: tracepoint provider definitions (`SC_LTTNG_TRACEPOINT_EVENT`) and syscall-number/arity registration (`TRACE_SYSCALL_TABLE`), generated from `arm-64-syscalls 6.0.7`.
- Important symbols/config: include guard `_TRACE_SYSCALLS_POINTERS_H`; `sc_exit(...)`, `sc_in/sc_out/sc_inout`, `ctf_integer`, `ctf_user_string`; override hooks `OVERRIDE_64_*` and `OVERRIDE_TABLE_64_*`; unconditional tail include of `<lttng/define_trace.h>` outside the guard.
- Dependencies/integration: depends on `<lttng/tracepoint-event.h>`, `<linux/syscalls.h>`, `arm-64-syscalls_pointers_override.h`, and `syscalls_pointers_override.h`; this is one half of the syscall instrumentation split, with pointer-containing syscalls here and architecture dispatch metadata in the `CREATE_SYSCALL_TABLE` branch.
- Risks/study notes: the file is generator-owned and version-pinned, so syscall numbers/signatures can drift with kernel ABI updates; pointer direction annotations are part of the trace ABI and easy to misclassify; newer syscalls (`io_uring_*`, `openat2`, `mount_setattr`, `futex_waitv`) and legacy ones coexist, so studies should compare the event definition and table row for the same syscall to confirm argument direction and arity.

## `sources/lttng-modules/include/instrumentation/syscalls/arm-64-syscalls_pointers_override.h`
- Purpose: tiny arm64 override shim; in practice it only overrides the `clone` table entry when `CREATE_SYSCALL_TABLE` is set.
- Important symbols/config: defines `OVERRIDE_TABLE_64_clone` and re-emits `TRACE_SYSCALL_TABLE(clone, clone, 220, 5)`; the non-table branch is intentionally empty.
- Dependencies/integration: included before the generic/generated arm64 pointer table so its `OVERRIDE_TABLE_*` macro suppresses the default `clone` row in the main generated header.
- Risks/study notes: the comment says “arm64 integer syscall definition override” although this is the pointers override file, which is a maintenance trap; the override currently duplicates the same `clone` mapping rather than changing it, so the value is in controlling ownership/special-casing rather than behavior visible here.

## `sources/lttng-modules/include/instrumentation/syscalls/compat_syscalls_integers.h`
- Purpose: architecture selector for compat integer-syscall tracing headers on 64-bit kernels.
- Important symbols/config: preprocessor dispatch on `CONFIG_X86_64`, `CONFIG_ARM64`, and `CONFIG_PPC64`, including `x86-32-syscalls_integers.h`, `arm-32-syscalls_integers.h`, or `powerpc-32-syscalls_integers.h`.
- Dependencies/integration: this is a thin aggregation layer; it relies entirely on Kconfig symbols and the included per-arch generated headers for actual tracepoint/table content.
- Risks/study notes: there is no local include guard, so safety depends on the included files’ guards; only x86_64/arm64/ppc64 compat cases are wired here, which is useful when studying which 32-bit ABIs are supported from 64-bit builds.

## `sources/lttng-modules/include/instrumentation/syscalls/compat_syscalls_pointers.h`
- Purpose: architecture selector for compat pointer-syscall tracing headers on 64-bit kernels.
- Important symbols/config: same dispatch pattern as the integer variant, keyed on `CONFIG_X86_64`, `CONFIG_ARM64`, and `CONFIG_PPC64`, but including the `*_syscalls_pointers.h` headers.
- Dependencies/integration: bridges Kconfig-selected compat ABI support to the generated per-architecture pointer syscall instrumentation.
- Risks/study notes: like the integer selector, it has no local guard and assumes child headers are idempotent; useful mainly as the entry point showing that compat tracing is split into integer and pointer halves.

## `sources/lttng-modules/include/instrumentation/syscalls/mips-32-syscalls_integers.h`
- Purpose: auto-generated MIPS 32-bit integer-syscall trace definitions and syscall table metadata, generated from `mips-32-syscalls 3.18.0`.
- Important symbols/config: dual-mode `CREATE_SYSCALL_TABLE`; additional `SC_ENTER` split, where no-argument entry probes use `SC_LTTNG_TRACEPOINT_EVENT_CLASS_NOARGS`/`INSTANCE_NOARGS`, while exit-side or non-entry probes use `SC_LTTNG_TRACEPOINT_EVENT`; override hooks are `OVERRIDE_32_*` and `OVERRIDE_TABLE_32_*`.
- Dependencies/integration: includes `<lttng/tracepoint-event.h>`, `<linux/syscalls.h>`, `mips-32-syscalls_integers_override.h`, and `syscalls_integers_override.h`; pairs with the MIPS pointer header to cover the full syscall surface, with integer-only syscalls living here.
- Risks/study notes: the generated syscall numbers are MIPS-o32 specific and old enough to be kernel-version-sensitive; the `SC_ENTER`/non-`SC_ENTER` bifurcation means entry and exit instrumentation differ structurally; studying this file is best done by tracking one syscall across its event definition and its `TRACE_SYSCALL_TABLE` row to see number/arity coupling.

## `sources/lttng-modules/include/instrumentation/syscalls/mips-32-syscalls_integers_override.h`
- Purpose: placeholder override file for MIPS integer syscall definitions.
- Important symbols/config: no macros or table overrides are defined here.
- Dependencies/integration: included by the generated MIPS integer header so local/custom overrides can be added without editing generated output.
- Risks/study notes: empty override files are deliberate extension points; when tracing unexpected behavior, verify whether downstream trees populate this hook.

## `sources/lttng-modules/include/instrumentation/syscalls/mips-32-syscalls_pointers.h`
- Purpose: auto-generated MIPS 32-bit pointer-syscall trace definitions and syscall table metadata, also generated from `mips-32-syscalls 3.18.0`.
- Important symbols/config: same `CREATE_SYSCALL_TABLE` split as the integer file; uses `SC_LTTNG_TRACEPOINT_EVENT` with `sc_in/sc_out/sc_inout` plus `ctf_user_string` for user pointers and `ctf_integer` for raw pointer/value capture; includes many legacy ABI forms (`socketcall`, `olduname`, `old_readdir`, `sysctl`) alongside newer syscalls.
- Dependencies/integration: depends on `<lttng/tracepoint-event.h>`, `<linux/syscalls.h>`, `mips-32-syscalls_pointers_override.h`, and `syscalls_pointers_override.h`; this is the companion to the integer header and carries the pointer-heavy portion of the MIPS syscall ABI.
- Risks/study notes: old ABI coverage and generator age increase drift risk versus modern kernels; pointer direction annotations materially affect trace semantics; several syscalls are expressed in multiplexed or legacy forms, so ABI study should separate “syscall name in tracepoint” from “actual kernel calling convention” when reading table rows.

## `sources/lttng-modules/include/instrumentation/syscalls/mips-32-syscalls_pointers_override.h`
- Purpose: MIPS-specific manual overrides for pointer-side syscall instrumentation, adding custom tracepoint definitions for affinity syscalls and custom table entries for `clone` and affinity rows.
- Important symbols/config: non-table branch defines `OVERRIDE_32_sched_setaffinity` and `OVERRIDE_32_sched_getaffinity` with explicit `SC_LTTNG_TRACEPOINT_EVENT` bodies; table branch defines `OVERRIDE_TABLE_32_clone`, `OVERRIDE_TABLE_32_sys_sched_setaffinity`, and `OVERRIDE_TABLE_32_sys_sched_getaffinity`.
- Dependencies/integration: included before the generated MIPS pointer header so these macros suppress or supplement generated content; the custom table rows wire syscall numbers `4120`, `4239`, and `4240`.
- Risks/study notes: `clone` is table-overridden with arity `0`, which visibly signals special ABI handling rather than normal argument extraction; the `OVERRIDE_TABLE_32_sys_*` macro names differ from the emitted tracepoint names (`sched_setaffinity`, `sched_getaffinity`), so correctness depends on the generator expecting exactly those override macro identifiers.
