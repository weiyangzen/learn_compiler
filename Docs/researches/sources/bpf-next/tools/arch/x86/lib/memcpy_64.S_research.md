# Research: sources/bpf-next/tools/arch/x86/lib/memcpy_64.S

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/lib/memcpy_64.S`
- 64-bit `memcpy` implementation with runtime alternative patching: if `X86_FEATURE_FSRM` is available, `__memcpy` becomes a short `rep movsb` path; otherwise it jumps to `memcpy_orig`.
- Depends on x86 alternative machinery and `cpufeatures.h`. The fallback uses 32-byte block copies plus size-tiered tail handling, with a direction choice intended to avoid memory false-dependence penalties.
- Risks/study notes: this is `memcpy`, not `memmove`; overlap is not a promised use case even though the fallback can copy backward. The interesting integration point is `ALTERNATIVE`, which makes CPU feature bits directly affect emitted control flow.
