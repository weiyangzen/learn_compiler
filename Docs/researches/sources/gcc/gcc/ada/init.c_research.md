# Research: sources/gcc/gcc/ada/init.c

## Purpose

`init.c` provides target-dependent GNAT runtime/compiler initialization support, with emphasis on mapping low-level synchronous faults into Ada exceptions and configuring per-target runtime behavior such as stack-overflow detection, signal/condition handler installation, floating-point setup, VMS feature toggles, and binder-provided global policy variables. It is one of the central OS adaptation files for the Ada runtime.

## Important APIs/data structures

- Binder/runtime globals:
  - `__gl_main_priority`, `__gl_main_cpu`, `__gl_time_slice_val`
  - `__gl_locking_policy`, `__gl_queuing_policy`, `__gl_task_dispatching_policy`
  - `__gl_priority_specific_dispatching`, `__gl_interrupt_states`
  - `__gl_exception_tracebacks`, `__gl_default_stack_size`, others
- Common query helpers:
  - `__gnat_get_interrupt_state`
  - `__gnat_get_specific_dispatching`
  - `__gnat_set_globals` stub kept for bootstrapping
- Core initialization entry point by target:
  - `__gnat_install_handler`
- Fault-to-exception hooks:
  - per-target `__gnat_error_handler`
  - `Raise_From_Signal_Handler` macro aliasing either `__gnat_raise_from_signal_handler` or `__gnat_raise_exception`
- Context fixup hooks:
  - `__gnat_adjust_context_for_raise` on targets where unwinding needs PC/SP surgery
- VMS-specific interfaces:
  - `__gnat_handle_vms_condition`
  - `__gnat_set_resignal_predicate`
  - `__gnat_set_features`
  - `__gnat_is_vms_v7`
- VxWorks-specific helpers:
  - `__gnat_map_signal`
  - `__gnat_reset_guard_page`
  - `__gnat_inum_to_ivec`
  - `__gnat_init_float`
- Representative VMS data structures:
  - `cond_sigargs`, `cond_subtests`, `cond_except`, `descriptor_s`, `feature`, `regsum`

## Control flow

- File-level control flow is selected almost entirely by target preprocessor branches (`_AIX`, `__hpux__`, `__linux__`, `VMS`, `__FreeBSD__`, `__vxworks`, `__APPLE__`, etc.).
- Shared startup state is defined before target branches:
  - binder-generated globals are declared here so shared libraries do not require binder object ownership
  - interrupt/dispatching policy query helpers return values computed by binder initialization
- For most Unix-like targets the pattern is:
  - define a target-specific `__gnat_error_handler`
  - optionally define `__gnat_adjust_context_for_raise`
  - install `sigaction` handlers in `__gnat_install_handler`
  - translate `SIGSEGV`, `SIGBUS`, `SIGFPE`, `SIGILL`, and related signals into Ada exceptions such as `storage_error`, `constraint_error`, or `program_error`
- Linux/HP-UX/Darwin/VxWorks paths additionally handle alternate signal stacks or PC/SP adjustment so unwinding works after guard-page faults.
- VMS is structurally different:
  - conditions are matched against translation tables (`dec_ada_cond_except_table`, `system_cond_except_table`)
  - `__gnat_handle_vms_condition` can resignal, map to imported exceptions, synthesize messages with `SYS$PUTMSG`, adjust context, and raise the mapped Ada exception
  - `__gnat_set_features` reads logical names, optionally constrains stack regions, and configures floating-point behavior
- VxWorks adds guard-page re-arming, trap-table installation for LEON, architecture-specific context repair, and floating-point initialization.

## Dependencies

- Runtime/compiler headers:
  - `runtime.h` or `config.h`/`system.h`
  - `adaint.h`, `raise.h`
- Extensive OS headers:
  - `signal.h`, `sys/ucontext.h`, `sys/time.h`, `unistd.h`, Mach headers, VMS headers, VxWorks headers, Xenomai headers
- External exception objects:
  - predefined GNAT exception data blocks like `constraint_error`, `program_error`, `storage_error`
- OS services:
  - `sigaction`, `sigaltstack`, `mlockall`, Mach VM queries, VMS `SYS$*` and `LIB$*` services, VxWorks task/vm APIs

## Integration points

- Called during Ada runtime/compiler startup to install synchronous-fault handling before ordinary elaboration/use.
- Consumed by binder-generated startup paths through the shared `__gl_*` global policy variables.
- Must stay synchronized with Ada-side initialization specs/bodies (`s-init.ads`, `s-init.adb`, and variants), as documented at the top of the file.
- Interfaces directly with platform unwinders/signal trampolines; several branches exist solely so GCC/GNAT exception propagation works correctly after stack probes or faulting instructions.
- VMS and VxWorks sections integrate with non-POSIX exception/signal systems that GNAT must map into Ada exceptions.

## Risks

- This file is highly platform-coupled and architecture-sensitive. Small changes can break only one target family and escape generic testing.
- Signal-to-exception mapping sometimes deliberately conflates real memory faults with stack overflows because exact discrimination is unavailable or too costly.
- Context-adjustment code modifies saved PC/SP/register state using target-specific instruction-pattern assumptions. If probing code or ABI conventions change, unwinding can fail or raise the wrong exception.
- VMS handling is especially fragile: condition-code tables, resignal policy, imported exceptions, logical-name feature toggles, and message synthesis all depend on legacy OS semantics.
- Several comments acknowledge non-task-safe or approximate logic, such as Solaris recursion tracking in signal handling.
- The file contains bootstrap-compatibility stubs and obsolete globals kept for older GNAT versions, increasing maintenance surface.

## Test/build signals

- Build signals:
  - compile path is target-selected; many branches are only compiled on specific OS/CPU combinations
  - successful bootstrap on a target is a major signal because the file participates in runtime startup and exception handling
  - debug builds benefit from runtime assertions and target-specific compile failures when headers or ABI structs drift
- Behavioral signals:
  - synchronous faults during stack probes should emerge as `Storage_Error` rather than raw process termination
  - arithmetic traps should become `Constraint_Error`
  - `__gnat_handler_installed` should be set after handler installation
  - binder policy queries should reflect `__gl_*` arrays/flags
  - VMS logical names and feature controls should alter runtime configuration through `__gnat_set_features`
- There are no embedded tests here. Confidence comes from target-specific GNAT regression runs, bootstrap success, ACATS/runtime exception coverage, and real fault-handling scenarios.
