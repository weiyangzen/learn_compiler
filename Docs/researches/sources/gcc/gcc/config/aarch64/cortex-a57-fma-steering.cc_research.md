# Research: sources/gcc/gcc/config/aarch64/cortex-a57-fma-steering.cc

## Purpose
Implements an RTL optimization pass that renames registers in FMUL/FMADD/FMSUB dependency chains so Cortex-A57-class cores can keep dependent FMA traffic on parity-matched pipelines and improve floating-point throughput.

## Important APIs/Data Structures
Core structures are `fma_node`, `fma_root_node`, `fma_forest`, and `func_fma_steering`. Key helper APIs include `rename_single_chain`, `is_fmac_op`, `is_fmul_op`, `is_fmul_fmac_insn`, the DFS walker over forests, and the GCC pass entry points `pass_data_fma_steering` and `make_pass_fma_steering`.

## Control Flow
The pass runs dataflow and regrename analysis, scans basic blocks for FMUL/FMAC roots, builds dependency forests from def-use chains, picks a target parity per forest based on current FPU balance, then renames chains so root/child destinations align with pipeline expectations. The pass frees forests during the rename DFS and reports balance data to the dump file when enabled.

## Dependencies
Depends heavily on GCC RTL infrastructure: DF analysis, `regrename`, def-use chains, machine attributes from `insn-attr.h`, recognition via `recog_memoized`, and AArch64 tune flags from `aarch64_tune_params`.

## Integration Points
Enabled only when the chosen tuning model sets `AARCH64_EXTRA_TUNE_RENAME_FMA_REGS` and optimization is at least `-O2`; `cortexa57.h` is the direct hook in this work item. It plugs into GCC's RTL pass pipeline and consumes instruction type attributes generated from the machine description.

## Risks
This pass is sensitive to def-use analysis quality and to exact attribute classification of FMA-like instructions. Missed chains are silently skipped, while incorrect renaming constraints could perturb correctness or fight later register allocation assumptions.

## Test/Build Signals
Useful signals are RTL dump comparisons, codegen tests for `-mcpu=cortex-a57`, and regressions that inspect register parity or performance-sensitive scheduling behavior. The pass gate itself is a build signal because it should stay dormant for nonparticipating tune models.
