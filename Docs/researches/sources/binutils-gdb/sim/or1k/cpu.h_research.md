# Research: sources/binutils-gdb/sim/or1k/cpu.h

Source group: `group-000632-edaad79e4915`
Grouped report: `Docs/researches/groups/group-000632-edaad79e4915_research.md`

## `sources/binutils-gdb/sim/or1k/cpu.h`

- Purpose: machine-generated CGEN header for the OR1K simulator CPU family (`or1k32bf`). It defines the simulated CPU state layout, register access API/macros, instruction argument/cache structures, and decode-time field extraction helpers.
- Important symbols/configuration:
  - `MAX_LIW_INSNS` / `MAX_PARALLEL_INSNS` are both `1`, so this target is modeled as single-issue/non-parallel here.
  - `OR1K32BF_CPU_DATA` contains the core hardware state: `h_pc`, `h_gpr[32]`, `h_atomic_reserve`, `h_atomic_address`, `h_roff1`.
  - `GET_H_PC` / `SET_H_PC` are not trivial accessors: `SET_H_PC` also copies the old PC into `SYS_PPC` via `SET_H_SYS_PPC`.
  - GPR access is virtualized through SPR space: `GET_H_GPR(index)` resolves to `GET_H_SPR(...)` rather than directly reading `h_gpr[]`.
  - Virtual register helpers cover scalar FP (`GET_H_FSR`), double FP packed across GPRs (`GET_H_FD32R`), 64-bit integer pairs (`GET_H_I64R`), and a very large set of SYS/MAC/TICK SPR aliases and bitfield accessors (`GET_H_SYS_SR_*`, `GET_H_SYS_FPCSR_*`, etc.).
  - Handwritten integration hooks are declared as `or1k32bf_fetch_register` and `or1k32bf_store_register`.
  - `MODEL_OR1200_DATA` and `MODEL_OR1200ND_DATA` are placeholders with no model-specific fields visible here.
  - `union sem_fields`, `struct argbuf`, and `struct scache` define the decoded-instruction buffer used by semantic execution and optional instruction cache / PBB machinery.
  - The `EXTRACT_IFMT_*` macros decode concrete instruction formats and compute derived operands such as branch targets and split immediates.
- Dependencies:
  - Includes `cgen-engine.h`; relies heavily on CGEN types/macros such as `USI`, `SI`, `BI`, `DF`, `SF`, `DI`, `IADDR`, `IDESC`, `SIM_CPU`, `CGEN_INSN_INT`, `EXTRACT_LSB0_*`, `SUBWORD*`, `JOIN*`, `SLLSI`, `ORSI`.
  - Depends on externally defined SPR constants like `SPR_GROUP_SYS`, `SPR_INDEX_SYS_SR`, and helper functions such as `or1k32bf_h_spr_get_raw`, `or1k32bf_h_spr_set_raw`, `or1k32bf_h_spr_field_get_raw`, `or1k32bf_h_spr_field_set_raw`.
  - Conditional `#if WITH_SCACHE_PBB` fields tie it into the simulator’s predecoded basic-block cache path.
- Integration role:
  - This header is the bridge between CGEN-generated decode/semantics and the OR1K simulator runtime.
  - Decode code uses the `EXTRACT_IFMT_*` macros to populate `argbuf.fields`.
  - Semantic handlers and debugger/register services use the accessor macros and declared cover functions.
  - The register aliasing suggests the simulator treats architectural GPRs as part of the SPR namespace for consistency with OR1K system-register semantics.
- Risks:
  - Macro-heavy generated code is difficult to audit; many accessors have hidden side effects or multiple evaluations risks if used carelessly.
  - The sheer volume of repetitive SPR/GPR aliases increases the chance of generation bugs being hard to spot manually.
  - `h_gpr[32]` exists in the hardware struct, but the public `GET_H_GPR`/`SET_H_GPR` path goes through SPR helpers; any divergence between raw storage and SPR-backed access would be subtle.
  - Bitfield helpers use CGEN bit numbering conventions; misunderstanding `EXTRACT_LSB0_*` or field positions would cause incorrect decode/debugging work.
  - This file is generated, so manual edits are not durable unless the CGEN source/regeneration flow is updated.
- Study notes:
  - Read this as an interface map, not hand-authored logic.
  - For control-flow behavior, start with `SET_H_PC`, `GET_H_SYS_NPC`, `GET_H_SYS_PPC`, and the branch/jump extraction macros.
  - For OR1K architectural state, focus on `SYS_SR`, `SYS_UPR`, `SYS_CPUCFGR`, and `SYS_FPCSR` field helpers.
  - For ABI/tooling relevance, the paired-register encodings in `GET_H_FD32R` / `GET_H_I64R` matter because 64-bit and FP values are represented across 32-bit GPR lanes.
