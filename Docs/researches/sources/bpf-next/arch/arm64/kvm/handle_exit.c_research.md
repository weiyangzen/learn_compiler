# Research: sources/bpf-next/arch/arm64/kvm/handle_exit.c

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/handle_exit.c`
- Purpose: main EL2 exit dispatcher for guest traps/exceptions on arm64 KVM.
- Important symbols/config:
  per-EC handlers such as `handle_hvc()`, `handle_smc()`, `kvm_handle_fpasimd()`, `kvm_handle_wfx()`, `kvm_handle_guest_debug()`, `handle_sve()`, `kvm_handle_ptrauth()`, `kvm_handle_eret()`, `handle_other()`;
  dispatch table `arm_exit_handlers[]`;
  top-level `handle_exit()` and early path `handle_exit_early()`;
  panic path `nvhe_hyp_panic_handler()`.
- Dependencies/integration:
  ties ESR exception classes to lower-level emulators, nested injection helpers, SMCCC handling, sysreg trap logic, debug delivery, and nVHE panic/backtrace support.
- Risks:
  many handlers special-case nested virtualization; a wrong forward/local decision changes architectural visibility of EL2.
  `handle_other()` is feature-gate heavy and treats “allowed but unexpectedly trapped” as a warning-worthy bug.
  panic handler intentionally reveals offsets/backtraces once panicking; appropriate for kernel fatal path, not for normal runtime.
- Study notes:
  read alongside `emulate-nested.c` and `hyp/include/hyp/switch.h`; this file is the policy dispatcher, not the low-level trap fixer.
