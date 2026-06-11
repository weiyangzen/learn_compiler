# Research: sources/bpf-next/arch/arm64/include/uapi/asm/ptrace.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/ptrace.h`
Purpose: arm64 ptrace/register-set UAPI for GP regs, FPSIMD, HW debug, SVE/SME/ZA/GCS, PAC masks/keys, and PSTATE bits.

Important symbols/configuration: `user_pt_regs`, `user_fpsimd_state`, `user_hwdebug_state`, `user_sve_header`, numerous `SVE_PT_*` and `ZA_PT_*` sizing/offset macros, ptrace request numbers like `PTRACE_PEEKMTETAGS`, and PSTATE/PSR bit definitions.

Dependencies/integration: foundational UAPI for ptrace, core dumps, signal frames, BPF perf aliasing, and KVM register mirroring.

Risks/study notes: many macros encode layout formulas rather than fixed structs because SVE/ZA are scalable. Endianness rules differ between FPSIMD `vregs[]` and SVE scalable register payloads; tools must respect that.
