# Research: sources/bpf-next/arch/x86/lib/copy_mc.c

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/copy_mc.c`
C wrappers for machine-check-tolerant copies into kernel or user memory. `enable_copy_mc_fragile()` flips a static key under `CONFIG_X86_MCE`; `copy_mc_to_kernel()` and `copy_mc_to_user()` choose among fragile bytewise recovery (`copy_mc_fragile`), ERMS fast-string recovery (`copy_mc_enhanced_fast_string`), or plain memcpy/copy_user fallback, while instrumentation hooks bracket copies. Integration role is the high-level policy layer above the assembly implementations in `copy_mc_64.S`. Risks/study notes: behavior changes materially with `CONFIG_X86_MCE` and `X86_FEATURE_ERMS`; user copy paths also wrap explicit uaccess windows.
