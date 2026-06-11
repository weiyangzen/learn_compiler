# Research: sources/bpf-next/arch/x86/include/asm/trace/fpu.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/trace/fpu.h`
Purpose: defines x86 FPU tracepoints around save/activation/deactivation/xstate validation events. It uses one `DECLARE_EVENT_CLASS(x86_fpu, ...)` and several `DEFINE_EVENT(...)` instances to avoid repeating payload layout.

Important symbols/configuration: payload includes `struct fpu *`, `load_fpu`, `xfeatures`, and `xcomp_bv`. `TP_fast_assign` only reads XSAVE header fields when `boot_cpu_has(X86_FEATURE_OSXSAVE)` is true.

Dependencies/integration: depends on Linux tracepoint infrastructure and on `struct fpu` / fpstate layout being available at inclusion sites. `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` are set for trace code generation, then `trace/define_trace.h` is included outside the include guard as required by the tracepoint pattern.

Risks/study notes: `xfeatures` and `xcomp_bv` are not assigned in the non-OSXSAVE path here, so correctness relies on tracepoint codegen/usage expectations rather than explicit zeroing in this snippet. The trace payload directly references `fpu->fpstate->regs.xsave.header`, so any fpstate layout change is trace-ABI relevant.
