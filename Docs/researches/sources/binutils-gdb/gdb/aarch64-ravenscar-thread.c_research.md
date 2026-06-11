# Research: sources/binutils-gdb/gdb/aarch64-ravenscar-thread.c

Source group: `group-000273-6b469ffa4839`
Grouped report: `Docs/researches/groups/group-000273-6b469ffa4839_research.md`

## `sources/binutils-gdb/gdb/aarch64-ravenscar-thread.c`
Purpose: AArch64 Ravenscar task/thread support by defining how saved task context buffers map onto GDB register numbers.

Important symbols/configuration:
- `aarch64_context_offsets[]` maps register numbers to offsets inside a Ravenscar task context block.
  - Many caller-saved GPRs (`X0`-`X18`) are `NO_OFFSET`.
  - Saved callee-saved GPRs start at `X19`.
  - `PC` reuses the LR offset because task switch is synchronous.
  - SIMD/FPU state has fixed offsets for `V0`-`V31`, `FPSR`, `FPCR`.
- `V_INIT_OFFSET` marks an offset relevant to vector/FPU initialization state.
- `static struct ravenscar_arch_ops aarch64_ravenscar_ops (...)` packages the mapping and FPU metadata.
- `register_aarch64_ravenscar_ops` installs those ops into `gdbarch`.

Dependencies:
- Depends on Ravenscar support framework (`ravenscar-thread.h`) plus AArch64 register numbering from `aarch64-tdep.h`.

Integration role:
- Enables Ravenscar-aware thread/task inspection for AArch64 bare-metal/runtime environments by teaching GDB how to reconstruct registers from saved Ada task contexts.

Risks:
- The offset table is pure ABI knowledge: any runtime/context-layout mismatch breaks register recovery.
- Large regions of state are marked unavailable by design (`NO_OFFSET`), so analyses must tolerate partial frames.
- The “PC is LR” rule is specific to synchronous task switching and can be wrong outside that convention.

Study notes:
- This file is mostly data, not logic. The main thing to study is which registers Ravenscar actually preserves and how that shapes debugging fidelity.
