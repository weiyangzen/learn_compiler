## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-x86_64.s`

Purpose: a generated `llvm-mca` regression test for Sapphire Rapids integer/core x86-64 instructions. It feeds a broad instruction corpus into `llvm-mca -instruction-tables` and locks down the reported micro-op count, latency, reciprocal throughput, load/store flags, side-effect flag, and per-port pressure.

Important configuration/symbols:
- `RUN:` fixes `-mtriple=x86_64-unknown-unknown -mcpu=sapphirerapids`.
- `CHECK` tables validate `#uOps`, `Latency`, `RThroughput`, `MayLoad`, `MayStore`, `HasSideEffects (U)`.
- Resource names are `SPRPort00`..`SPRPort11` plus `SPRPortInvalid`.
- Coverage is intentionally wide: ALU ops (`add*`, `sub*`, `adc*`, `sbb*`, `and/or/xor`), bit-test/bit-manipulation, shifts/rotates, string ops, I/O ops, system ops (`cpuid`, `rdmsr`, `wrmsr`, `invlpg`), atomics (`cmpxchg*`, `xadd*`, `xchg*`), and flag/string/loop instructions.

Dependencies/integration role:
- Depends on LLVM MC parsing, the Sapphire Rapids scheduling model used by `llvm-mca`, and `FileCheck`.
- Serves as a model lockfile: if scheduler tables, aliases, or instruction classifications change, this test detects it.
- The resource-pressure blocks validate not just headline timing numbers but port mapping consistency across many instruction forms.

Risks:
- Extremely brittle by design; any scheduler tweak or asm-printing normalization change can require mass regeneration.
- Alias normalization is visible in checks (`cbw` -> `cbtw`, `cwde` -> `cwtl`, `cdqe` -> `cltq`, `setnb` -> `setae`, etc.), so failures may come from printer changes rather than scheduling changes.
- Some outputs are surprising and worth treating carefully in reviews, e.g. `addq $7, %rdi` and `subq $7, %rdi` showing `0` uOps / `0.00` throughput in this model.
- `lock` memory forms often share the same pressure profile as unlocked forms here; if hardware modeling becomes more detailed, this file will churn heavily.

Study notes:
- Register-only ALU ops are mostly cheap and symmetric; memory forms add predictable load/store port usage.
- String/I/O/system instructions are the expensive outliers and are consistently marked `U`.
- Compare reg/mem/`lock` variants side by side; the file is organized to make those model deltas easy to inspect.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-x87.s`

Purpose: a Sapphire Rapids `llvm-mca` regression test focused on legacy x87 FPU instructions, including arithmetic, comparisons, stack motion, conversions, environment/state save-restore, and transcendental operations.

Important configuration/symbols:
- Same `RUN:` shape as the previous file, but the instruction set is x87-specific.
- The check tables again pin `#uOps`, latency, throughput, memory side effects, and port pressure.
- Coverage includes stack-register arithmetic (`fadd`, `fsub`, `fmul`, `fdiv` families), integer conversion forms (`fi*`, `fist*`, `fild*`), environment/control ops (`fldcw`, `fldenv`, `fnstenv`, `fninit`), full-state ops (`frstor`, `fnsave`, `fxsave`, `fxrstor`), and transcendental/complex ops (`f2xm1`, `fcos`, `fsin`, `fsincos`, `fxtract`, `fyl2x`).

Dependencies/integration role:
- Depends on `llvm-mca`’s x87 modeling plus MC parsing/printing and `FileCheck`.
- Provides regression coverage for a legacy but still modeled execution domain that is easy to break when scheduler data is modernized around SSE/AVX.
- The port-pressure tables show whether x87 ops are treated as pure FPU work, load/store hybrids, or heavyweight state-management instructions.

Risks:
- x87 mnemonics and printed aliases are historically quirky; the check output already normalizes `fwait` to `wait`.
- Several state/environment instructions are duplicated in the source (`frstor`, `fnsave` appear twice), so failures can fan out noisily.
- Many instructions are modeled with `100` latency / `0.25` throughput placeholders, suggesting coarse or sentinel-like scheduling rather than highly granular modeling.
- `SPRPortInvalid` pressure is nonzero in this test set, notably around `fsqrt`, which is a sign to treat these numbers as model assertions, not direct hardware measurements.

Study notes:
- Simple x87 stack arithmetic/comparison generally maps to 1 uOp with modest latency; memory and integer-conversion forms add load pressure and extra uOps.
- State save/restore ops (`fldenv`, `fnstenv`, `fxsave`, `fxrstor`) dominate cost and resource usage.
- This file is useful for learning which x87 ops LLVM models precisely versus which ones are effectively “expensive side-effecting legacy ops.”

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-xsave.s`

Purpose: a small targeted `llvm-mca` regression test for XSAVE/XRSTOR-family state-management instructions and XCR access instructions on Sapphire Rapids.

Important configuration/symbols:
- `RUN:` again fixes `x86_64` plus `-mcpu=sapphirerapids`.
- Covered ops are `xgetbv`, `xrstor`, `xrstors`, `xsave`, and `xsetbv`.
- Checks validate the same instruction-table columns and the final port-pressure mapping.

Dependencies/integration role:
- Depends on the Sapphire Rapids scheduler model for privileged/system state-management instructions.
- Complements the broader x86 and x87 files by isolating XSAVE-domain behavior, which has very different microarchitectural cost from ordinary ALU/FPU instructions.
- Useful as a narrow canary for changes in modeling of XCR access and architectural state save/restore.

Risks:
- Very small coverage: no addressing variants, no `xsavec/xsaveopt/xsaves`, and only one memory operand shape.
- These instructions are side-effecting and model-sensitive; minor backend changes can shift many checked numbers at once.
- `xrstor`/`xrstors` are checked as both load and store capable here, so any future refinement in side-effect classification will break the file.

Study notes:
- `xgetbv`/`xsetbv` are expensive register/system ops with no normal load/store footprint.
- `xrstor`/`xrstors` concentrate pressure on load-related ports, while `xsave` is the heaviest instruction in the file and spreads work across execution plus store resources.
- Because the sample is tiny, this file is best read as a scheduler sanity check, not exhaustive XSAVE coverage.
