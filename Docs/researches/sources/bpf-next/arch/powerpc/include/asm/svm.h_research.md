# Research: sources/bpf-next/arch/powerpc/include/asm/svm.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/svm.h`
- Small helper header for secure virtual machine state.
- Under `CONFIG_PPC_SVM`, `is_secure_guest()` checks `MSR_S` via `mfmsr()`, and `get_dtl_cache_ctor()` conditionally returns `dtl_cache_ctor`; otherwise secure-guest detection is hard-false.
- Integration role is letting generic allocation/setup code choose secure-guest-specific constructors or behaviors.
- Study note: the secure-guest predicate is purely MSR-bit-based here, so its correctness depends on call context being the current guest execution context.
