# Research: sources/bpf-next/arch/arm64/include/uapi/asm/sigcontext.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/sigcontext.h`
Purpose: arm64 signal-frame UAPI, including base `sigcontext` and extensible records for FPSIMD, ESR, POE, SVE, TPIDR2, FPMR, ZA, ZT, and GCS.

Important symbols/configuration: `struct sigcontext`, `_aarch64_ctx`, magic constants like `FPSIMD_MAGIC`, `SVE_MAGIC`, `ZA_MAGIC`, `GCS_MAGIC`, `extra_context`, and the large `SVE_SIG_*`, `ZA_SIG_*`, `ZT_SIG_*` layout macros.

Dependencies/integration: consumed by signal delivery/return, debuggers, crash tools, and any userspace that manually parses signal frames.

Risks/study notes: this is a carefully versioned extensible record format. Comments explicitly document which records must stay inside the 4K reserved area and how larger opt-in contexts are chained. Misparsing live-vs-nonlive SVE/ZA state is a common hazard.
