# Research: sources/bpf-next/arch/x86/kernel/fpu/xstate.c

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/fpu/xstate.c`
- Purpose: core x86 XSAVE/XRSTOR state management. It enumerates CPU xfeatures, computes kernel/user XSAVE layouts, initializes XCR0/XSS/XFD, converts between internal compacted buffers and user ABI format, and exposes helpers used by signal, ptrace, KVM, coredump, and arch_prctl paths.
- Important symbols/configuration: `xfeature_names[]`, `xsave_cpuid_features[]`, cached layout arrays `xstate_offsets[]`/`xstate_sizes[]`/`xstate_flags[]`, uncompacted traversal order `xfeature_uncompact_order[]`, feature gating via `fpu_kernel_cfg`/`fpu_user_cfg`/`guest_default_cfg`, and init entrypoints `fpu__init_system_xstate()` / `fpu__init_cpu_xstate()`.
- Layout logic: `setup_xstate_cache()` caches CPUID-reported size/offset/flags; `xfeature_get_offset()` handles standard vs compacted format; `xstate_calculate_size()`/`init_xstate_size()` derive kernel/user/default buffer sizes; `paranoid_xstate_size_valid()` cross-checks CPU sizes against C structs and fails XSAVE enablement if mismatched.
- ABI conversion/integration: `__copy_xstate_to_uabi_buf()` and `copy_uabi_to_xstate()` translate between kernel hardware-dependent storage and uncompacted user ABI buffers; they special-case PKRU, validate user headers/MXCSR, and preserve supervisor bits. These are the main bridges for signals, ptrace, and KVM.
- Dynamic features/XFD: `__xfd_enable_feature()`, `fpstate_realloc()`, permission tracking (`xstate_request_perm()`), and `arch_prctl` plumbing implement opt-in growth for dynamic user state (notably AMX-style large states), including sigaltstack size checks before granting permission.
- Risks/study notes: many paths rely on exact CPUID/MSR semantics and buffer alignment; supervisor/independent features are easy to mishandle; `copy_uabi_to_xstate()` iterates all `XFEATURE_MAX` entries and assumes cached offsets/sizes are valid for enabled states; initialization deliberately disables XSAVE on any enumeration inconsistency instead of limping along.
