# Research: sources/binutils-gdb/gdb/nat/aarch64-scalable-linux-sigcontext.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/aarch64-scalable-linux-sigcontext.h`
- Purpose: compatibility header for Linux AArch64 signal/ptrace layouts covering SVE and SME/ZA state, used when system kernel headers do not provide the needed macros.
- Important symbols/configuration: `SVE_MAGIC`, `struct sve_context`, `struct user_sve_header`, `struct user_za_header`, VL/VQ bounds (`SVE_VQ_*`, `SVE_VL_*`), payload sizing/offset macros (`SVE_SIG_*`, `SVE_PT_*`, `ZA_PT_*`), and `SVE_PT_REGS_*` flag meanings.
- Dependencies/integration: relies on Linux UAPI types/macros already being visible (`_aarch64_ctx`, `__u16`, `PR_SVE_*`, `user_fpsimd_state`); guarded by `#ifndef SVE_SIG_ZREGS_SIZE` and `#ifndef ZA_PT_SIZE` so kernel-provided definitions win.
- Risks/study notes: this file is ABI-sensitive; any offset/size mistake corrupts sigcontext or regset decoding. Several comments document live/non-live SVE state rules and SSVE FFR zero semantics, which are easy to mishandle.
