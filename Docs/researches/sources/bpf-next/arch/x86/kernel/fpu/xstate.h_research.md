# Research: sources/bpf-next/arch/x86/kernel/fpu/xstate.h

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/fpu/xstate.h`
- Purpose: internal xstate header for wrappers and small policy helpers around XSAVE/XRSTOR, signal-frame access, XFD tracking, and group permission lookup.
- Important symbols: `xstate_init_xcomp_bv()`, `xstate_get_group_perm()`, `xfeatures_mask_supervisor()`, `xfeatures_mask_independent()`, `update_pkru_in_sigframe()`, `os_xsave()`, `os_xrstor()`, `xsave_to_user_sigframe()`, `xrstor_from_user_sigframe()`, `os_xrstor_safe()`.
- Assembly interface: `XSTATE_OP`, `XSTATE_XSAVE`, and `XSTATE_XRESTORE` abstract instruction selection across `XSAVE`, `XSAVEOPT`, `XSAVEC`, `XSAVES`, `XRSTOR`, and `XRSTORS`, with exception-table handling baked in.
- XFD support: on `CONFIG_X86_64`, `xfd_set_state()` and `xfd_update_state()` synchronize `MSR_IA32_XFD` with `fpstate->xfd`; debug builds additionally validate that XSAVE/XRSTOR masks do not touch unallocated dynamic components.
- Integration role: this file is the thin inline layer consumed by the rest of FPU code, signal code, and restore/save paths; it hides feature selection and ABI details but depends on global state such as `fpu_kernel_cfg`, `init_fpstate`, and current task FPU structures.
- Study note: the signal-frame helpers intentionally force uncompacted user-visible format even when the kernel stores compacted state.
