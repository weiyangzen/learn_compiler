# Research: sources/bpf-next/arch/mips/include/asm/msa.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/msa.h`
Purpose: interface for MIPS SIMD Architecture state save/restore, register access, enablement, and control-register access.

Important symbols/configuration:
- External state helpers: `_save_msa`, `_restore_msa`, `_init_msa_upper`, plus typed vector register readers/writers `read_msa_wr_*` and `write_msa_wr_*`.
- `read_msa_wr()` / `write_msa_wr()` dispatch on `enum msa_2b_fmt`.
- `enable_msa()`, `disable_msa()`, `is_msa_enabled()` manipulate `MIPS_CONF5_MSAEN` via CP0 config5.
- `thread_msa_context_live()` uses `TIF_MSA_CTX_LIVE`.
- `__BUILD_MSA_CTL_REG` generates accessors for control registers `ir`, `csr`, `access`, `save`, `modify`, `request`, `map`, `unmap`.
- Bitfield definitions for `MSA_IR_*` and `MSA_CSR_*`.

Dependencies:
- Depends directly on `asm/mipsregs.h` and `asm/inst.h`, plus task/thread flag infrastructure.
- Toolchain compatibility is handled by `TOOLCHAIN_SUPPORTS_MSA` with raw-encoding fallbacks for `cfcmsa`/`ctcmsa`.

Integration role:
- Used by context-switch/FPU code and by any kernel code that needs direct access to MSA vector or control registers.

Risks:
- Correctness depends on CPU feature checks and FPU hazard sequencing around config5 toggles.
- The format-dispatch API will `BUG()` on invalid `fmt`; callers must validate inputs.
- Toolchain fallback paths duplicate instruction encodings in macros, which are brittle.

Study notes:
- Separate “state management” (`save_msa`, `restore_msa`) from “register I/O” (`read_msa_wr`, control-register builders).
- The constant-folding checks around `cpu_has_msa` are a deliberate optimization pattern.
