# Research: sources/bpf-next/arch/s390/kvm/trace.h

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/kvm/trace.h`
- Purpose: defines lower-level, vCPU-centric s390 KVM tracepoints, especially SIE entry/exit and intercepted-instruction handling.
- Important symbols: common VCPU trace-field macros (`VCPU_*_COMMON`) mirror the `VCPU_EVENT` debug format; events include storage-key instructions, pfault init/done, SIE entry/fault/exit, intercepted instruction/program/validity conditions, and instruction-specific traces for SIGP, DIAG, control-register loads/stores, prefix/STAP/STFL/STSI/STHYI, and operation exceptions.
- Dependencies: Linux tracepoints plus s390 decoder headers (`asm/dis.h`, `asm/sie.h`) for symbolic instruction/intercept names.
- Integration role: this is the detailed execution-level tracing surface for privileged instruction handling and intercept analysis.
- Risks: trace event payloads reconstruct decoded instruction words from `ipa`/`ipb`; any divergence from actual hardware encoding logic would confuse offline analysis.
- Study notes: pair these events with `priv.c`, `sigp.c`, and intercept handlers. Many handlers emit both debug events and tracepoints; the tracepoints are richer for tooling.
